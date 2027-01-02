---
slug: nginx-n8n-reverse-proxy
title: "n8n за Nginx: WebSocket редактора, долгие workflow и большие payload'ы"
problem: "n8n открывается через Nginx, но редактор пишет «Connection lost», workflow падают с 504 по таймауту, а загрузка файлов — с 413."
tags: ["n8n", "reverse-proxy", "websocket", "timeout", "uploads"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## В чём проблема

n8n — не обычный HTTP API: редактор держит постоянное WebSocket-соединение для стриминга статуса выполнения, долгие workflow могут превысить стандартный 60-секундный таймаут прокси, а загрузка файлов и большие payload'ы упираются в лимит тела по умолчанию 1 МБ. Без правильных заголовков и таймаутов вы получаете:

- **«Connection lost»** — заголовки `Upgrade`/`Connection` не пробрасываются, и WebSocket-рукопожатие не проходит.
- **504 на долгих workflow** — Nginx закрывает соединение с апстримом через `proxy_read_timeout` (60 с по умолчанию), пока n8n ещё выполняет workflow.
- **413 при загрузке** — `client_max_body_size 1m` меньше отправляемого payload'а.
- **Неправильные webhook-URL** — n8n генерирует ссылки вида `http://localhost:5678`, потому что не заданы `N8N_HOST`, `N8N_PROTOCOL` и `WEBHOOK_URL`.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream n8n {
    server 127.0.0.1:5678;
}

server {
    listen 80;
    listen [::]:80;
    server_name n8n.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name n8n.example.com;

    ssl_certificate     /etc/letsencrypt/live/n8n.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/n8n.example.com/privkey.pem;

    # Соответствует дефолтному N8N_FORMDATA_FILE_SIZE_MAX (200 MiB)
    client_max_body_size 200m;
    client_body_timeout 300s;

    # HSTS (раскомментируйте, когда HTTPS заработает на всех поддоменах)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://n8n;
        proxy_http_version 1.1;

        # WebSocket для редактора
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Передаём информацию об исходном запросе
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # Долгие workflow
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_connect_timeout 60s;

        # Стримим большие загрузки/скачивания без буферизации
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_cache off;
        proxy_max_temp_file_size 0;
    }
}
```

В окружении n8n задайте:

```env
N8N_HOST=n8n.example.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.example.com/
N8N_PROXY_HOPS=1
N8N_PUSH_BACKEND=websocket
N8N_SECURE_COOKIE=true
# Увеличьте, если нужны payload'ы больше 16 MiB
# N8N_PAYLOAD_SIZE_MAX=64
# N8N_FORMDATA_FILE_SIZE_MAX=200
```

Если n8n стоит за Cloudflare или другим CDN, добавьте в `location` также `proxy_set_header Origin $scheme://$host;`, чтобы избежать отклонения WebSocket с ошибкой «invalid origin».

## Что менять под себя

- **`server_name`** и **`ssl_certificate` / `ssl_certificate_key`** — ваш домен и пути к сертификатам.
- **`client_max_body_size`** — выставьте `200m`, чтобы соответствовать дефолтному `N8N_FORMDATA_FILE_SIZE_MAX` (200 MiB). n8n также проверяет `N8N_PAYLOAD_SIZE_MAX` (по умолчанию 16 MiB); поднимайте оба лимита согласованно, если нужны большие payload'ы.
- **`proxy_read_timeout` / `proxy_send_timeout`** — 3600 с покрывает большинство долгих workflow; у n8n есть и собственные внутренние таймауты выполнения.
- **`proxy_buffering off`** — нужен, если вы стримите SSE или используете большие загрузки; также избавляет от буферизации WebSocket-кадров.
- **`N8N_PROXY_HOPS=1`** — сообщает n8n, что он за одним reverse proxy, чтобы генерируемые URL использовали `X-Forwarded-*`.
- **`N8N_PUSH_BACKEND=websocket`** — заставляет редактор использовать WebSocket вместо SSE; оставляйте, если полагаетесь на live-обновления выполнения.
- **Не добавляйте `Content-Security-Policy` на уровне Nginx** — он применяется ко всем маршрутам и может сломать Chat Trigger, предпросмотр бинарных данных и формы. Используйте `N8N_CONTENT_SECURITY_POLICY` внутри n8n.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. WebSocket-рукопожатие редактора: ожидаем 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: n8n.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://n8n.example.com/

# 3. Публичный webhook URL должен быть https://n8n.example.com/, а не http://localhost:5678
curl -s https://n8n.example.com/webhook-test/ | head -c 200

# 4. Загружаем файл больше 1 МБ и убеждаемся, что в error.log нет 413
curl -F "file=@/tmp/testfile" https://n8n.example.com/webhook-test/upload
```

## Чек-лист, если что-то всё ещё не работает

- [ ] **«Connection lost» в редакторе** — нет заголовков `Upgrade`/`Connection`, `proxy_http_version` не 1.1, или не проброшен `Origin` при работе через CDN.
- [ ] **504 во время долгого workflow** — `proxy_read_timeout` всё ещё 60 с; поднимите его в `location`.
- [ ] **413 при загрузке** — мал `client_max_body_size`, либо срабатывает `N8N_PAYLOAD_SIZE_MAX` / `N8N_FORMDATA_FILE_SIZE_MAX` на стороне n8n.
- [ ] **Webhook-URL показывают `localhost:5678`** — не заданы `N8N_HOST`, `N8N_PROTOCOL` и `WEBHOOK_URL` или отсутствует `N8N_PROXY_HOPS`.
- [ ] **502 Bad Gateway** — n8n не слушает `127.0.0.1:5678`, или Nginx не может до него достучаться в Docker (используйте имя сервиса вместо `127.0.0.1`).
- [ ] **Большие скачивания обрываются на 1 ГБ** — включён `proxy_buffering` с дефолтным `proxy_max_temp_file_size 1g`; поставьте `proxy_buffering off` или поднимите лимит.
- [ ] **Редактор работает, но некоторые ноды падают** — на уровне прокси добавлен `Content-Security-Policy`; перенесите его в `N8N_CONTENT_SECURITY_POLICY` внутри n8n.
- [ ] **WebSocket-рукопожатие возвращает 400** — заголовок `Origin` не совпадает с публичным хостом; задайте `proxy_set_header Origin $scheme://$host;`.