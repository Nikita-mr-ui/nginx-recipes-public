---
slug: gzip-brotli-static-cache
title: "Сжатие Gzip и Brotli в Nginx + кэширование статики для быстрой загрузки"
problem: "JS-бандлы, CSS и JSON-ответы API отдаются без сжатия, замедляя загрузку сайта и ухудшая Core Web Vitals."
tags: ["gzip", "brotli", "cache", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## В чём проблема

По умолчанию Nginx сжимает через Gzip только `text/html`, оставляя JSON-ответы API, JavaScript, CSS и SVG без сжатия. А без явных заголовков `Cache-Control` и `Vary: Accept-Encoding` браузеры заново скачивают статику при каждом обновлении страницы.

## Рабочий конфиг

```nginx
http {
    # Gzip-сжатие (встроено в стандартный Nginx)
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 5;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        application/rss+xml
        image/svg+xml;

    server {
        listen 80;
        server_name example.com;
        root /var/www/app/dist;

        # Долгий кэш для статики с хешами в именах (например, app.a1b2c3.js)
        location ~* \.(?:js|css|woff2|svg|png|jpg|jpeg|webp|avif)$ {
            add_header Cache-Control "public, max-age=31536000, immutable";
            access_log off;
            try_files $uri =404;
        }

        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
        }
    }
}
```

## Опционально: сжатие Brotli (если установлен модуль `ngx_brotli`)

В официальной сборке Nginx модуль Brotli не включён из коробки, но если установлен пакет `libnginx-mod-brotli` (Debian/Ubuntu), добавь эти строки рядом с `gzip`:

```nginx
brotli on;
brotli_comp_level 5;
brotli_static on;
brotli_types text/plain text/css text/xml text/javascript application/javascript application/json image/svg+xml;
```

## Что менять под себя

- `gzip_comp_level 5` — оптимальный баланс между нагрузкой на CPU и степенью сжатия (уровни 6–9 сильно грузят процессор почти без выигрыша в размере).
- `gzip_min_length 1024` — не сжимать мелкие ответы меньше 1 КБ, где накладные расходы больше экономии.
- Не добавляй `image/png`, `image/jpeg` или `font/woff2` в `gzip_types` — они уже сжаты.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Запрашиваем JS или JSON с заголовком Accept-Encoding: gzip (ожидается Content-Encoding: gzip)
curl -I -H "Host: example.com" -H "Accept-Encoding: gzip" http://127.0.0.1/assets/app.a1b2c3.js
```

## Чек-лист, если сжатие не включается

- [ ] В ответе нет `Content-Encoding: gzip` — проверь, что `Content-Type` ответа есть в `gzip_types`, а его размер больше `gzip_min_length` (1024 байта).
- [ ] Локальный антивирус или корпоративный прокси вырезает заголовок `Accept-Encoding` при проверке.
- [ ] `nginx -t` ругается на `brotli on` — модуль `ngx_brotli` не установлен или не подключён через `load_module modules/ngx_http_brotli_filter_module.so;` в начале `nginx.conf`.
- [ ] `add_header` внутри `location` сбросил заголовки уровня выше — помни о правилах наследования `add_header` в Nginx.