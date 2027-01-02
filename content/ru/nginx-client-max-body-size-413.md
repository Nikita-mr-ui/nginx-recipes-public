---
slug: nginx-client-max-body-size-413
title: "Nginx 413 Request Entity Too Large: куда ставить client_max_body_size"
problem: "Загрузка файлов возвращает 413, даже если client_max_body_size уже увеличен: директива стоит не в том контексте, перекрыта вложенным location или лимит есть у прокси/приложения перед Nginx."
tags: ["413", "client_max_body_size", "uploads", "reverse-proxy"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-01"
---

## В чём проблема

`413 Request Entity Too Large` означает, что Nginx (или что-то перед ним) отклонил тело запроса ещё до приложения. В Nginx этим управляет директива `client_max_body_size`, по умолчанию **1m**. Увеличение не помогает по одной из причин:

- **Не тот контекст** — директива стоит в `location /`, а запрос попадает в другой `location`, у которого свой `client_max_body_size` (или наследуется из `server`/`http`).
- **Перекрытие во вложенном location** — regex-локация (`location ~ \.php`) или точная локация обрабатывает загрузку и имеет меньшее унаследованное значение.
- **Лимит внешнего прокси** — Cloudflare (100 МБ на Free/Pro), балансировщик или ещё один Nginx перед вашим возвращает 413 раньше.
- **Лимит приложения** — Express `body-parser`/`multer`, Django `DATA_UPLOAD_MAX_MEMORY_SIZE`, PHP `upload_max_filesize`/`post_max_size`; 413 отдаёт приложение, а не Nginx.
- **Chunked-загрузка** — нет `Content-Length`, и как только суммарный размер превышает лимит, Nginx всё равно возвращает 413.
- **`client_max_body_size 0`** полностью отключает проверку (не рекомендуется для публичных эндпоинтов).

## Рабочий конфиг (Nginx 1.26 / 1.27+)

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    # Лимит по умолчанию для всего сайта (наследуется, если не переопределён)
    client_max_body_size 10m;
    client_body_timeout 60s;

    # Небольшой JSON API — держим лимит жёстким
    location /api/ {
        client_max_body_size 1m;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Эндпоинт загрузки — поднимаем лимит только здесь
    location /upload {
        client_max_body_size 2g;
        client_body_timeout 300s;

        # Стримим тело в бэкенд без буферизации на диск
        proxy_request_buffering off;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }

    # Опционально: кастомная страница для 413
    # error_page 413 = @too_large;
    # location @too_large {
    #     return 413 "File too large\n";
    # }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Если Nginx — только reverse proxy перед другим Nginx, задайте `client_max_body_size` на **обоих** уровнях; сработает меньшее значение:

```nginx
location / {
    proxy_pass http://backend;
    proxy_http_version 1.1;

    client_max_body_size 2g;
    proxy_request_buffering off;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Что менять под себя

- **`client_max_body_size`** — ставьте в самом узком контексте, которому это нужно (`location /upload`), а не глобально. Суффиксы `m`/`g` поддерживаются; `0` отключает проверку.
- **`client_body_timeout`** — сколько Nginx ждёт между чтениями тела; медленные клиенты могут упереться в него даже ниже лимита размера.
- **`proxy_request_buffering off`** — стримит тело в бэкенд; удобно для больших загрузок, но бэкенд должен уметь принимать поток.
- **`client_body_temp_path`** — где Nginx хранит буферизованные тела; следите за свободным местом, если буферизация остаётся включённой.
- **Внешний прокси / CDN** — у Cloudflare на Free/Pro лимит 100 МБ; поднимите его в тарифе или грузите файлы частями. У AWS ALB свои ограничения.
- **Лимиты приложения** — Express `express.json({ limit: '2gb' })` / `multer({ limits: { fileSize: ... } })`; PHP `upload_max_filesize`, `post_max_size`; Django `DATA_UPLOAD_MAX_MEMORY_SIZE` и `FILE_UPLOAD_MAX_MEMORY_SIZE`.
- **`error_page 413`** — опционально свой ответ; без него Nginx отдаёт встроенную страницу 413.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Смотрим, какой server/location реально обрабатывает запрос
sudo nginx -T | grep -n "client_max_body_size"

# 3. Загружаем файл больше прежнего лимита и ждём 200 вместо 413
truncate -s 5M /tmp/test5m.bin
curl -i -F "file=@/tmp/test5m.bin" https://app.example.com/upload

# 4. Убеждаемся, что на жёстком API-локации 413 всё ещё работает
curl -i -F "file=@/tmp/test5m.bin" https://app.example.com/api/upload

# 5. Смотрим, откуда пришёл 413 (Nginx, приложение или CDN)
curl -I -X POST -H "Content-Length: 200000000" https://app.example.com/upload
```

Заголовок `Server` в ответе на шаг 5 покажет, кто именно вернул 413 — Nginx или прокси/приложение выше.

## Чек-лист, если 413 всё ещё происходит

- [ ] **`client_max_body_size` стоит не в том блоке** — выполните `sudo nginx -T | grep -n client_max_body_size` и проверьте, какой `server`/`location` реально обрабатывает путь.
- [ ] **Вложенный location перекрывает лимит** — regex- или точная локация (`location ~ \.php`) может иметь меньшее унаследованное значение.
- [ ] **Лимит внешнего прокси/CDN** — Cloudflare 100 МБ, балансировщик или ещё один Nginx перед вашим; проверьте заголовок `Server` и логи прокси.
- [ ] **Лимит приложения** — Express `body-parser`/`multer`, PHP `post_max_size`, ограничения Django; Nginx пропускает запрос, а 413 отдаёт приложение.
- [ ] **Chunked-загрузка** — нет `Content-Length`; Nginx отклоняет, как только суммарное тело превышает лимит.
- [ ] **Слишком маленький `client_body_timeout`** — медленные загрузки падают даже ниже лимита размера (обычно 408, но некоторые клиенты показывают это как 413).
- [ ] **Диск заполнен / `client_body_temp_path`** — при включённой буферизации Nginx не может записать временный файл и отклоняет запрос.
- [ ] **`client_max_body_size 0`** — отключает проверку для контекста; не используйте на публичных эндпоинтах.
- [ ] **HTTP/2** — `client_max_body_size` работает так же; если 413 только на HTTP/2, проверьте лимит тела у фронтового прокси.