---
slug: nginx-nextcloud-reverse-proxy
title: "Nextcloud за Nginx: WebDAV, загрузка больших файлов и редиректы CalDAV/CardDAV"
problem: "Nextcloud работает через Nginx, пока загрузка большого файла не упирается в 413/504, WebDAV-клиент не получает файлы нулевого размера, а автообнаружение CalDAV/CardDAV не срабатывает из-за отсутствия редиректов."
tags: ["nextcloud", "webdav", "reverse-proxy", "caldav", "carddav", "uploads"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---
## В чём проблема

Nextcloud — не просто PHP-приложение: он использует WebDAV, чанковую загрузку и служебные URL для автообнаружения. За Nginx чаще всего ломаются четыре вещи:

- **WebDAV и `.well-known`** — Nextcloud ожидает `/remote.php/dav/`, `/remote.php/webdav/` и редиректы с `/.well-known/caldav` и `/.well-known/carddav`. Без них клиенты (DAVx⁵, macOS, Thunderbird) не могут найти сервер.
- **Большие загрузки** — стандартный `client_max_body_size 1m` возвращает `413`; проксирование буферизует всё тело и может отдать `504` или записать файлы нулевого размера при chunked transfer encoding.
- **iOS/Safari «Connection Closed»** — апстрим отдаёт заголовок `Upgrade`, который мобильные клиенты не переваривают; его нужно скрывать.
- **Заголовки reverse proxy** — без `trusted_proxies`, `overwriteprotocol` и `X-Forwarded-Proto` Nextcloud генерирует ссылки `http://` и отклоняет WebDAV-клиенты.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

```nginx
upstream php-handler {
    server 127.0.0.1:9000;
    # server unix:/run/php/php8.2-fpm.sock;
}

server {
    listen 80;
    listen [::]:80;
    server_name cloud.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name cloud.example.com;

    ssl_certificate     /etc/letsencrypt/live/cloud.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cloud.example.com/privkey.pem;

    root /var/www/nextcloud;

    # Большие загрузки (соответствует тесту с 2G-файлом ниже)
    client_max_body_size 10G;
    client_body_timeout 300s;

    fastcgi_buffers 64 4K;

    # HSTS (раскомментируйте, когда HTTPS заработает на всех поддоменах)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # --- Автообнаружение CalDAV / CardDAV ---
    location ^~ /.well-known {
        location = /.well-known/carddav {
            return 301 /remote.php/dav/;
        }
        location = /.well-known/caldav {
            return 301 /remote.php/dav/;
        }
        location /.well-known/acme-challenge {
            try_files $uri $uri/ =404;
        }
        location /.well-known/pki-validation {
            try_files $uri $uri/ =404;
        }
        return 301 /index.php$request_uri;
    }

    # --- Клиенты Microsoft DAV ---
    location = / {
        if ($http_user_agent ~ ^DavClnt) {
            return 302 /remote.php/webdav/$is_args$args;
        }
    }

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # --- Блокировка внутренних путей ---
    location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)(?:$|/) {
        return 404;
    }
    location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
        return 404;
    }

    # --- PHP-FPM (должен быть выше блоков статики) ---
    location ~ \.php(?:$|/) {
        rewrite ^/(?!index|remote|public|cron|status|ocs\/v[12]|ocs-provider\/.+|core\/ajax\/update|updater\/.+|.+\/richdocumentscode(_arm64)?\/proxy) /index.php$request_uri;

        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        set $path_info $fastcgi_path_info;

        try_files $fastcgi_script_name =404;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $path_info;
        fastcgi_param HTTPS on;

        fastcgi_pass php-handler;

        # PHP-FPM не поддерживает chunked transfer encoding.
        # Оставляйте включённым, иначе WebDAV-загрузки создают файлы нулевого размера.
        fastcgi_request_buffering on;
        fastcgi_read_timeout 3600s;
        fastcgi_send_timeout 3600s;
        fastcgi_connect_timeout 60s;
        fastcgi_max_temp_file_size 0;
    }

    # --- Статические файлы ---
    location ~ \.(?:css|js|mjs|svg|gif|ico|jpg|png|webp|wasm|tflite|map|ogg|flac|mp4|webm)$ {
        try_files $uri /index.php$request_uri;
        add_header Cache-Control "public, max-age=15778463" always;
        add_header Referrer-Policy "no-referrer" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Permitted-Cross-Domain-Policies "none" always;
        add_header X-Robots-Tag "noindex, nofollow" always;
        access_log off;
    }

    location ~ \.(otf|woff2?)$ {
        try_files $uri /index.php$request_uri;
        expires 7d;
        access_log off;
    }

    # --- Редирект со старого пути WebDAV ---
    location /remote {
        return 301 /remote.php$request_uri;
    }

    # --- Фронт-контроллер ---
    location / {
        try_files $uri $uri/ /index.php$request_uri;
    }

    # Скрываем заголовок Upgrade — иначе iOS/Safari получают «Connection Closed»
    proxy_hide_header Upgrade;
}
```

В `config/config.php` укажите, что Nextcloud стоит за доверенным прокси:

```php
<?php
$CONFIG = array (
  'trusted_proxies' => ['10.0.0.1'],
  'overwriteprotocol' => 'https',
  'overwrite.cli.url' => 'https://cloud.example.com',
);
```

## Если Nginx — только reverse proxy перед другим Nginx

Редиректы `.well-known` и `proxy_hide_header Upgrade` разместите на **внешнем** прокси, а буферизацию ответа отключите, чтобы большие скачивания не упирались в стандартный лимит 1 ГБ:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name cloud.example.com;

    ssl_certificate     /etc/letsencrypt/live/cloud.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cloud.example.com/privkey.pem;

    client_max_body_size 10G;

    location / {
        proxy_pass http://nextcloud-backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Пропускаем большие загрузки/скачивания без буферизации
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_max_temp_file_size 0;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location = /.well-known/carddav {
        return 301 $scheme://$host/remote.php/dav/;
    }
    location = /.well-known/caldav {
        return 301 $scheme://$host/remote.php/dav/;
    }

    proxy_hide_header Upgrade;
}
```

Если внешний прокси управляется панелью (Nginx Proxy Manager, Cloudflare), задайте `client_max_body_size` и `proxy_hide_header Upgrade` в расширенных настройках панели.

## Что менять под себя

- **`root /var/www/nextcloud`** — путь к установке Nextcloud на сервере с PHP-FPM.
- **`ssl_certificate` / `ssl_certificate_key`** — укажите реальные пути к сертификатам (например, Let's Encrypt `fullchain.pem` / `privkey.pem`).
- **`php-handler`** — используйте `127.0.0.1:9000` или Unix-сокет вашего пула PHP-FPM.
- **`client_max_body_size`** — под самый большой файл (в примере `10G`, чтобы прошёл тест с 2G-файлом).
- **`trusted_proxies` / `overwriteprotocol`** — обязательны, когда TLS терминируется на Nginx; иначе Nextcloud генерирует `http://`-ссылки и DAV-клиенты не подключаются.
- **`fastcgi_request_buffering on`** — оставляйте включённым; `off` — известная причина файлов нулевого размера при chunked-загрузке.
- **`proxy_hide_header Upgrade`** — нужен только когда Nextcloud стоит за ещё одним прокси; ставьте его на этот прокси, а не на сервер с PHP-FPM.
- **`resolver`** — если бэкенд — имя Docker-контейнера, которое может сменить IP, добавьте `resolver 127.0.0.11 valid=10s;` и используйте переменную в `proxy_pass`.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Редиректы CalDAV/CardDAV должны вернуть 301 на /remote.php/dav/
curl -I https://cloud.example.com/.well-known/caldav
curl -I https://cloud.example.com/.well-known/carddav

# 3. Эндпоинт WebDAV отвечает (401 без авторизации — норма, не 404)
curl -I https://cloud.example.com/remote.php/dav/

# 4. Загружаем 2G-файл и убеждаемся, что в error.log нет 413/504
truncate -s 2G /tmp/testfile && curl -T /tmp/testfile -u user:pass https://cloud.example.com/remote.php/dav/files/user/testfile

# 5. На iOS/macOS добавляем аккаунт по CalDAV URL https://cloud.example.com — автообнаружение должно сработать
```

## Чек-лист, если что-то всё ещё не работает

- [ ] **413 при загрузке** — `client_max_body_size` слишком мал, либо у внешнего прокси (Cloudflare, балансировщик) свой меньший лимит.
- [ ] **504 при большой загрузке** — поднимите `fastcgi_read_timeout`, `proxy_read_timeout` и `max_execution_time` в PHP; запросы MOVE при chunked-загрузке часто упираются в 60s.
- [ ] **Файлы нулевого размера по WebDAV** — установлен `fastcgi_request_buffering off`. Поставьте `on`: PHP-FPM требует Content-Length и не умеет chunked transfer encoding.
- [ ] **Не работает автообнаружение CalDAV/CardDAV** — нет редиректов `/.well-known/caldav` и `/.well-known/carddav` на внешнем прокси, либо Nextcloud за прокси, а редиректы стоят на бэкенде вместо фронтенда.
- [ ] **iOS пишет «Connection Closed»** — на reverse proxy перед Nextcloud отсутствует `proxy_hide_header Upgrade;`.
- [ ] **Редиректы ведут на `http://`** — в `config.php` не задан `overwriteprotocol => 'https'` или прокси не передаёт `X-Forwarded-Proto`.
- [ ] **502 Bad Gateway** — сокет/порт PHP-FPM в `php-handler` не совпадает с реальным листенером, или Nextcloud недоступен с прокси.
- [ ] **Скачивание обрывается на 1 ГБ** — включён `proxy_buffering` с дефолтным `proxy_max_temp_file_size 1g`; поставьте `proxy_buffering off` или поднимите лимит на внешнем прокси.