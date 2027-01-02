---
slug: nginx-proxy-cache-api-static
title: "Nginx Proxy Cache: кэширование API и статики с use_stale"
problem: "Ответы API и статические файлы уходят в бэкенд на каждый запрос, потому что proxy_cache не настроен, либо при недоступности бэкенда Nginx отдаёт ошибку вместо устаревшего кэша."
tags: ["cache", "proxy_cache", "api", "static", "use_stale", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## В чём проблема

`proxy_cache` в Nginx позволяет хранить ответы бэкенда на диске и отдавать их без обращения к приложению. Частые причины, почему кэш не работает:

- **Кэш никогда не срабатывает** — `proxy_cache` не включён в `location`, или путь к кэшу объявлен не в том контексте (он должен быть в `http {}`).
- **API-ответы кэшируются для авторизованных** — в `proxy_cache_key` не входит идентификатор пользователя, или отсутствуют `proxy_cache_bypass`/`proxy_no_cache`.
- **Cache stampede** — десятки одновременных запросов к одному протухшему элементу все уходят в бэкенд; `proxy_cache_lock` не задан.
- **Устаревшие данные при сбоях** — при 5xx или таймауте бэкенда Nginx возвращает ошибку вместо последнего валидного кэша; `proxy_cache_use_stale` отсутствует.
- **Кэш не обновляется** — не включены `proxy_cache_background_update` и `proxy_cache_use_stale updating`, поэтому первый запрос после истечения срока ждёт бэкенд.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

Все директивы `proxy_cache_path` и `map` размещаются в контексте `http`.

```nginx
# Зона кэша на диске (метаданные в shared memory, данные на диске)
proxy_cache_path /var/cache/nginx/apicache
    levels=1:2
    keys_zone=apicache:100m
    max_size=2g
    inactive=60m
    use_temp_path=off;

# Обход кэша для авторизованных запросов
map $http_authorization $skip_cache_auth {
    default 0;
    ~.      1;
}

# Обход кэша для запросов с ?nocache
map $arg_nocache $skip_cache_arg {
    default 0;
    ~.      1;
}

upstream api_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    listen [::]:80;
    server_name api.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # Ключ кэша: схема, метод, хост, полный URI (включая query string)
    proxy_cache_key "$scheme$request_method$host$request_uri";

    # Статика — долгий кэш, immutable
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|webp|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
        try_files $uri =404;
    }

    # API — кэшируем GET-ответы, обходим авторизованные запросы
    location /api/ {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Включаем кэш
        proxy_cache apicache;
        proxy_cache_valid 200 301 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_valid any 5m;

        # Обход для авторизации и явного no-cache
        proxy_cache_bypass $skip_cache_auth $skip_cache_arg;
        proxy_no_cache  $skip_cache_auth $skip_cache_arg;

        # Отдаём устаревшее при ошибках/таймаутах бэкенда
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_background_update on;

        # Защита от cache stampede
        proxy_cache_lock on;
        proxy_cache_lock_timeout 5s;
        proxy_cache_lock_age 10s;

        # Ревалидация через If-None-Match / If-Modified-Since
        proxy_cache_revalidate on;

        # Отладочный заголовок: HIT / MISS / BYPASS / EXPIRED / STALE / UPDATING / REVALIDATED
        add_header X-Cache-Status $upstream_cache_status always;
    }
}
```

## Что менять под себя

- **`proxy_cache_path`** — директория, размер `keys_zone` (`100m`), `max_size` (`2g`), `inactive` (`60m`). Каталог кэша должен быть доступен на запись пользователю воркера Nginx: `sudo mkdir -p /var/cache/nginx/apicache && sudo chown www-data:www-data /var/cache/nginx/apicache`.
- **`proxy_cache_key`** — по умолчанию Nginx использует URI; добавление `$scheme$request_method$host` предотвращает коллизии между хостами/методами. Включайте cookie или заголовки в ключ только если ответ зависит от пользователя.
- **`proxy_cache_valid`** — `200 301 302 10m` для успешных ответов; `404 1m` для кэширования промахов; `any 5m` как fallback.
- **`proxy_cache_use_stale`** — отдавать устаревший контент при `error`, `timeout`, `http_500`–`504` или пока идёт `updating`-подзапрос.
- **`proxy_cache_background_update on`** — сразу вернуть stale-ответ и обновить кэш асинхронно.
- **`proxy_cache_lock on`** — только один запрос на ключ кэша уходит в бэкенд при промахе; остальные ждут. `proxy_cache_lock_timeout 5s` и `proxy_cache_lock_age 10s` ограничивают ожидание.
- **`proxy_cache_bypass` / `proxy_no_cache`** — обход для авторизованных (`$http_authorization`) и явного `?nocache`. Обе директивы должны использовать одни и те же переменные, чтобы обойдённые ответы не сохранялись.
- **`proxy_cache_revalidate on`** — отправляет `If-Modified-Since` / `If-None-Match` в бэкенд при истечении кэша, позволяя получить `304 Not Modified` вместо полного ответа.
- **`$upstream_cache_status`** — отладочный заголовок: `MISS`, `BYPASS`, `EXPIRED`, `STALE`, `UPDATING`, `REVALIDATED`, `HIT`.

## Проверка

```bash
# 1. Создаём директорию кэша
sudo mkdir -p /var/cache/nginx/apicache
sudo chown www-data:www-data /var/cache/nginx/apicache

# 2. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 3. Первый запрос должен быть MISS, второй — HIT
curl -I https://api.example.com/api/items | grep -i X-Cache-Status
curl -I https://api.example.com/api/items | grep -i X-Cache-Status

# 4. Авторизованный запрос должен обходить кэш
curl -I -H "Authorization: Bearer test" https://api.example.com/api/items | grep -i X-Cache-Status

# 5. Stale при ошибке бэкенда: останавливаем бэкенд и повторяем запрос
sudo systemctl stop api_backend
curl -I https://api.example.com/api/items | grep -i X-Cache-Status
sudo systemctl start api_backend

# 6. Статика отдаётся напрямую с долгим кэшем
curl -I https://api.example.com/assets/app.js | grep -i Cache-Control
```

Ожидаемо: `MISS`, затем `HIT` для анонимных запросов; `BYPASS` для авторизованных; `STALE`, когда бэкенд недоступен, а валидная запись кэша ещё есть.

## Чек-лист, если что-то всё ещё не работает

- [ ] **`X-Cache-Status` всегда `MISS`** — `proxy_cache` не задан в `location`, каталог кэша отсутствует/недоступен для записи, или ответ содержит `Cache-Control: no-store`/`private`, а `proxy_ignore_headers` не настроен.
- [ ] **`X-Cache-Status` всегда `BYPASS`** — `proxy_cache_bypass` срабатывает на каждый запрос; проверьте regex в `map` (например, `$http_authorization` присутствует во всех запросах).
- [ ] **Авторизованные видят закэшированные данные** — в `proxy_cache_bypass` и `proxy_no_cache` нет `$http_authorization`, или ключ кэша не включает идентификатор пользователя.
- [ ] **502/504 при недоступности бэкенда вместо stale** — `proxy_cache_use_stale` не содержит нужного условия (`error`, `timeout`, `http_502`), или запись кэша уже вытеснена по `inactive`.
- [ ] **После истечения срока все запросы уходят в бэкенд** — `proxy_cache_lock` выключен, поэтому каждый конкурентный запрос вызывает отдельный поход в upstream.
- [ ] **`unknown "apicache" zone` на `nginx -t`** — `proxy_cache_path` объявлен внутри `server`, а не в `http`.
- [ ] **Кэш не обновляется после восстановления бэкенда** — выключен `proxy_cache_background_update` или отсутствует `proxy_cache_use_stale updating`.
- [ ] **Статика всё ещё идёт в бэкенд** — отсутствует блок `location ~* \.(css|js|...)` или запрос до него не доходит из-за конфликтующего regex.