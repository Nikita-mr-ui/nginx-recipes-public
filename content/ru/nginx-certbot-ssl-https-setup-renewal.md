---
slug: nginx-certbot-ssl-https-setup-renewal
title: "SSL/HTTPS и Certbot в Nginx: рабочий конфиг, хук продления и частые ошибки"
problem: "HTTPS не открывается или сертификат молча протухает из-за неполной цепочки сертификатов, закрытого 80-го порта или отсутствия reload после продления Certbot."
tags: ["ssl", "https", "certbot", "letsencrypt", "tls", "renewal"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## В чём проблема

После запуска `certbot --nginx` или ручной настройки SSL обычно возникает одна из четырёх проблем:

- **Браузер показывает `NET::ERR_CERT_AUTHORITY_INVALID`** — сервер отдаёт только листовой сертификат без промежуточной цепочки (частая ошибка, когда в `ssl_certificate` указан `cert.pem` вместо `fullchain.pem`).
- **Сертификат истёк, хотя Certbot пишет, что обновил его** — Nginx перезагрузился до записи новых файлов или не получил `reload` после продления.
- **`SSL_do_handshake() failed` в `error.log`** — перепутан путь к сертификату, не совпадает приватный ключ или конфликт протоколов TLS.
- **Проверка Certbot падает с `Timeout during authorization`** — в фаерволе закрыт 80-й порт, и Let's Encrypt не может прочитать `/.well-known/acme-challenge/`.

В большинстве случаев причина не в самом Certbot, а в конфигурации Nginx: неверный файл сертификата, обрезанная цепочка или отсутствие хука перезагрузки.

## Рабочий конфиг

```nginx
# /etc/nginx/conf.d/example.com.conf

server {
    listen 80;
    listen [::]:80;
    server_name example.com;

    # Путь валидации Certbot HTTP-01 ДОЛЖЕН быть доступен по обычному HTTP
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        default_type "text/plain";
    }

    # Весь остальной трафик: постоянный редирект на HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;                              # Синтаксис для Nginx 1.25.1+
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # Не раскомментируй, если ssl_protocols / ssl_session_cache уже заданы выше (будет ошибка дублирования)
    # include /etc/letsencrypt/options-ssl-nginx.conf;
    # ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

Ключевые моменты:

- **`fullchain.pem`**, а не `cert.pem` — этот файл содержит и ваш сертификат, и промежуточный сертификат центра сертификации, чтобы клиенты могли построить цепочку доверия.
- **`listen 80` должен оставаться открытым** — проверка HTTP-01 у Certbot использует 80-й порт даже после включения HTTPS. Его закрытие — главная причина тихого истечения сертификатов.
- **`http2 on;`** отдельной директивой — актуальный синтаксис для Nginx 1.25.1+; запись `listen 443 ssl http2;` считается устаревшей.
- **`location ^~ /.well-known/acme-challenge/`** должен идти до редиректа `return 301`, иначе Certbot не сможет подтвердить домен.

### Автоматическое продление с правильным хуком перезагрузки

Системный таймер или cron Certbot регулярно запускает `certbot renew`. Важно делать `reload` Nginx **только после** успешного выпуска новых файлов:

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
/usr/bin/systemctl reload nginx
```

```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Либо пропишите хук в `/etc/letsencrypt/cli.ini`:

```ini
deploy_hook = systemctl reload nginx
```

> **`systemctl reload nginx`** предпочтительнее, чем `restart`: `reload` перечитывает новые файлы сертификатов без разрыва активных соединений. Если сертификат выпускался командой `certbot --nginx` (а не `certonly --webroot`), Certbot настраивает этот хук автоматически.

## Что менять под себя

- **Доменные имена** — замени `example.com` в `server_name`, а также в путях `ssl_certificate` и `ssl_certificate_key`. Имя папки в `/etc/letsencrypt/live/` должно точно совпадать с именем сертификата.
- **Путь `root` для проверки** — укажи в блоке `acme-challenge` ту же директорию, которую использует Certbot (`/var/www/html` или корень вашего сайта).
- **Протоколы TLS** — для публичного сайта безопасный стандарт `TLSv1.2 TLSv1.3`. Для закрытых внутренних API, где вы контролируете всех клиентов, можно оставить только `TLSv1.3`.
- **Редирект HTTP→HTTPS и HSTS** — блок `return 301` является стандартом. Если нужен HSTS, добавь `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;` внутрь блока `server` на 443 порту, но только после того, как убедился, что HTTPS работает на всех поддоменах.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Проверяем отдачу HTTPS по HTTP/2 без ошибок сертификата
curl -I --http2 https://example.com

# 3. Проверяем полную цепочку сертификатов (в конце должно быть "Verify return code: 0 (ok)")
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | grep -E "s:|i:|Verify return code"

# 4. Проверяем 301-редирект с HTTP на HTTPS
curl -I http://example.com

# 5. Проверяем, что путь проверки Certbot НЕ редиректится (ожидается 404, а НЕ 301)
curl -I http://example.com/.well-known/acme-challenge/test

# 6. Проверяем наличие хука и запускаем тестовое продление
ls -l /etc/letsencrypt/renewal-hooks/deploy/
sudo certbot renew --dry-run
```

## Чек-лист, если всё равно не работает

- [ ] Убедись, что сертификат существует и путь совпадает — выполни `sudo certbot certificates` и проверь `/var/log/letsencrypt/letsencrypt.log`.
- [ ] Используй `fullchain.pem`, а не `cert.pem` — `cert.pem` содержит только листовой сертификат и ломает проверку цепочки в браузерах и `curl`.
- [ ] Проверь имя директории в `/etc/letsencrypt/live/` — при расхождении с `server_name` или `--cert-name` Nginx выдаст ошибку `PEM_read_bio_X509_AUX()` при `reload`.
- [ ] Порт `80` должен быть открыт во всех фаерволах — закрытие 80-го порта после включения HTTPS приводит к тихому истечению сертификата через 90 дней.
- [ ] Блок `acme-challenge` стоит до `return 301` — если запрос к `/.well-known/acme-challenge/` получает `301`, продление не сработает.
- [ ] Nginx перезагружается после каждого продления — используй `--deploy-hook "systemctl reload nginx"` или скрипт в `renewal-hooks/deploy/`.
- [ ] Проверь `error.log` на наличие `SSL_do_handshake() failed` или `certificate verify failed` — это указывает на несоответствие ключа и сертификата или неполную цепочку.
- [ ] Сверь хеши сертификата и приватного ключа — выполни `openssl x509 -noout -modulus -in /etc/letsencrypt/live/example.com/fullchain.pem | openssl md5` и `openssl rsa -noout -modulus -in /etc/letsencrypt/live/example.com/privkey.pem | openssl md5` (хеши должны совпадать).
- [ ] Запускай `sudo nginx -t` после каждой правки — при синтаксической ошибке Nginx не подхватит обновлённый сертификат.