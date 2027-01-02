---
slug: security-hardening-hide-headers
title: "Nginx security hardening: блокировка ботов, .env, .git и скрытие версии"
problem: "Сканеры и боты собирают информацию о сервере через заголовок Server, а через открытые .env и .git утекают секреты и исходный код."
tags: ["security", "hardening", "bots", "dotfiles", "server_tokens"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## В чём проблема

Три типовые дыры в дефолтной конфигурации Nginx:

- **`Server: nginx/1.26.0`** в каждом ответе — бесплатная разведка для атакующего: он сразу знает версию и может подобрать CVE.
- **`.env` и `.git/` в docroot** отдаются как обычная статика. Через `.git/HEAD` и `.git/config` восстанавливается вся история коммитов и ключи, а `.env` содержит пароли и API-токены.
- **Автоматические сканеры и AI-боты** (`SemrushBot`, `MJ12bot`, `GPTBot`, `Scrapy`, `python-requests`) создают паразитную нагрузку и выкачивают контент.

Дефолтный `server_tokens on` не отключает версию, а `try_files $uri $uri/ /index.html` в SPA отдаёт любой существующий файл, включая `.env`.

## Рабочий конфиг

```nginx
# /etc/nginx/conf.d/security-hardening.conf

# 1. Скрываем версию Nginx в заголовке Server и на страницах ошибок
server_tokens off;

# 2. Блокируем ботов по User-Agent (map живёт только в http-контексте)
map $http_user_agent $bad_bot {
    default 0;
    ~*(SemrushBot|MJ12bot|AhrefsBot|GPTBot|Scrapy|python-requests|Go-http-client|curl|wget) 1;
}

server {
    listen 80;
    server_name example.com;
    root /var/www/app;

    # Боты получают 444 — Nginx рвёт соединение без ответа
    if ($bad_bot) {
        return 444;
    }

    # 3. Блокируем доступ к скрытым файлам и каталогам (.env, .git, .htaccess, .DS_Store)
    #    Regex-локейшены проверяются раньше обычных префиксных, поэтому SPA-fallback
    #    не успеет отдать index.html на /.env
    location ~ /\.(?!well-known) {
        deny all;
        access_log off;
        log_not_found off;
    }

    # 4. Блокируем бэкапы и дампы, которые часто остаются рядом с кодом
    location ~* \.(bak|old|orig|save|swp|sql|db|log|conf|ini|yml|yaml)$ {
        deny all;
        access_log off;
        log_not_found off;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Почему именно так:

- **`server_tokens off`** убирает версию из `Server` и из HTML-тела ошибок, но оставляет само слово `nginx`. Полностью убрать заголовок можно только модулем `headers-more` (`more_clear_headers Server;`), это опционально.
- **`location ~ /\.(?!well-known)`** блокирует любой путь, начинающийся с точки, но пропускает `/.well-known/acme-challenge/` — иначе сломается продление Let's Encrypt.
- **`^~` не нужен**: regex-локейшен срабатывает раньше обычного префиксного `location /`, поэтому SPA-fallback не успеет отдать `index.html` на `/.env`.
- **`map` вместо `if`** — компилируется один раз при старте и работает за O(1) на каждом запросе, тогда как `if` с regex пересчитывается каждый раз.
- **`return 444`** — Nginx-специфичный код: соединение закрывается без ответа, бот не получает даже `403` и не понимает, что его заблокировали.

## Что менять под себя

- **`server_name`** и **`root`** — подставьте свой домен и путь к docroot.
- **Список ботов** — добавьте или уберите UA в `map`. Для AI-краулеров (GPTBot, ClaudeBot, CCBot) достаточно одной строки через `|`.
- **`curl`/`wget` в списке** — блокируйте только если не используете их для мониторинга; иначе health-check'и начнут получать 444.
- **`return 444` vs `return 403`** — `444` тише для логов и жёстче для бота; `403` полезен, если нужно отладить, кого именно режем.
- **`server_tokens off`** можно вынести в `http {}`, если хотите применить ко всем виртуальным хостам сразу.
- **`log_not_found off`** в блокирующих локейшенах убирает шум из error.log от сканеров, долбящих `/.env`.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Заголовок Server не должен содержать версию (ожидается "Server: nginx" без "/1.26.0")
curl -I -H "Host: example.com" http://127.0.0.1/

# 3. .env и .git должны отдавать 403 (или 444 — тогда curl вернёт пустой ответ)
curl -I -H "Host: example.com" http://127.0.0.1/.env
curl -I -H "Host: example.com" http://127.0.0.1/.git/HEAD

# 4. Бот должен получить 444 (curl покажет "Empty reply from server" или код 000)
curl -I -H "Host: example.com" -A "SemrushBot" http://127.0.0.1/

# 5. Легитимный путь /.well-known/acme-challenge/ должен остаться доступен
curl -I -H "Host: example.com" http://127.0.0.1/.well-known/acme-challenge/test
```

## Чек-лист, если что-то не срабатывает

- [ ] `map` объявлен внутри `server` или `location` — директива работает только в контексте `http`.
- [ ] `location ~ /\.` перехватил `/.well-known/` — добавлено отрицание `(?!well-known)`, иначе Certbot перестанет продлевать сертификат.
- [ ] SPA-fallback отдаёт `index.html` на `/.env` — regex-локейшен должен идти в конфиге **до** `location /` или иметь приоритет; проверьте порядок и `^~`.
- [ ] `server_tokens off` не убрал слово `nginx` — это ожидаемо; для полного удаления нужен `more_clear_headers Server;` из `headers-more-nginx-module`.
- [ ] Боты всё равно проходят — `map` сравнивает `$http_user_agent`; проверьте, что переменная не переопределена и `if ($bad_bot)` стоит на уровне `server`, а не после `try_files`.
- [ ] `nginx -t` ругается на `more_clear_headers` — модуль не установлен; закомментируйте строку или поставьте `libnginx-mod-http-headers-more-filter`.
- [ ] Блокировка `curl`/`wget` ломает мониторинг — исключите их из списка или используйте отдельный `location` для health-check с `allow`/`deny`.