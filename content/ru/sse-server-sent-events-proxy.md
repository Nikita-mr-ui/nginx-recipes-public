---
slug: sse-server-sent-events-proxy
title: "Nginx + SSE (Server-Sent Events): поток событий без буферизации"
problem: "EventSource подключается, но события приходят одной пачкой в конце стрима или соединение рвётся через 60 секунд из-за буферизации ответа в Nginx."
tags: ["sse", "streaming", "proxy_buffering", "eventsource"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-29"
---

## В чём проблема

SSE — это долгоживущий HTTP-ответ с `Content-Type: text/event-stream`. По умолчанию Nginx сначала вычитывает ответ бэкенда в свои буферы (`proxy_buffering on`) и только потом отдаёт клиенту, а простаивающее проксируемое соединение закрывает через `proxy_read_timeout` (60 секунд). Плюс gzip в Nginx тоже буферизует вывод. В результате события либо приходят с задержкой/пачкой в конце, либо соединение тихо умирает посреди стрима. Нужно отключить буферизацию и кеширование ответа в этом `location`, поднять таймауты чтения/отправки, выключить gzip именно тут и (опционально) попросить бэкенд отдавать заголовок `X-Accel-Buffering: no`.

## Рабочий конфиг

```nginx
server {
    listen 80;
    server_name example.com;

    location /events/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Отдаём чанки клиенту сразу, без накопления в буфере
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding on;

        # Держим долгоживущее соединение открытым между событиями
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;

        # gzip копит чанки в собственном буфере — для SSE его выключаем
        gzip off;
    }
}
```

## Альтернатива со стороны бэкенда

Nginx распознаёт заголовок ответа `X-Accel-Buffering: no` и отключает буферизацию для конкретного ответа, даже если в `location` оставлены значения по умолчанию. Удобно, когда стримят только отдельные эндпоинты:

```js
// Пример на Express
res.setHeader('Content-Type', 'text/event-stream');
res.setHeader('Cache-Control', 'no-cache');
res.setHeader('Connection', 'keep-alive');
res.setHeader('X-Accel-Buffering', 'no'); // говорим Nginx не буферизовать этот ответ
res.flushHeaders();
```

`proxy_buffering off;` на уровне `location` всё равно предсказуемее — заголовок лишь переопределяет поведение для одного ответа, а не заменяет настройку.

## Что менять под себя

- **`location /events/`** — ваш SSE-маршрут; префикс должен совпадать с тем, что использует `new EventSource(...)` на фронтенде.
- **Таймауты** — `3600s` разумный дефолт для чатов/уведомлений; увеличьте, если события редкие. Таймер сбрасывается при каждом новом чанке, поэтому долгий стрим с heartbeat никогда не упрётся в таймаут.
- **`Connection ""`** — сбрасывает заголовок, чтобы работал HTTP/1.1 keepalive к upstream; без него Nginx шлёт `Connection: close` на апгрейдах.
- **Cloudflare / CDN перед Nginx** — шлите heartbeat-комментарий (например, `: ping\n\n`) каждые 15–30 секунд и держите `Cache-Control: no-cache`; простаивающий SSE-стрим за CDN могут закрыть.
- **gzip** — если `gzip on` включён глобально в `http {}` с широким `gzip_types`, исключите `text/event-stream` или переопределите `gzip off;` в этом `location`.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Смотрим, как события приходят в реальном времени (-N отключает буферизацию самого curl)
curl -N -H "Host: example.com" -H "Accept: text/event-stream" http://127.0.0.1/events/

# 3. Заголовки ответа: text/event-stream, без Content-Length, chunked transfer
curl -s -D - -o /dev/null --max-time 3 -H "Host: example.com" http://127.0.0.1/events/ | grep -i -E "content-type|transfer-encoding|content-length"
```

## Чек-лист, если события всё равно приходят пачками или обрываются

- [ ] События приходят только при закрытии стрима — не указан `proxy_buffering off`, наследуется `proxy_buffering on` из `http`, или gzip сжимает `text/event-stream`.
- [ ] Соединение рвётся примерно через 60 секунд — дефолтный `proxy_read_timeout`; поднимите его в SSE-`location`.
- [ ] Бэкенд делает `res.flush()`, а клиент всё равно получает пачку — буферизует CDN или балансировщик перед Nginx; настройте и его.
- [ ] Бэкенд отдаёт `X-Accel-Buffering: no`, но это игнорируется — в `proxy_ignore_headers` указан `X-Accel-Buffering` (уберите его) или ответ вообще не идёт через Nginx.
- [ ] Глобальный `gzip on` с `gzip_types *` или `text/event-stream` в списке — добавьте `gzip off;` в SSE-`location` или уберите тип из списка.
- [ ] Браузерный `EventSource` бесконечно переподключается — ответ должен сохранять `Content-Type: text/event-stream`, а бэкенд должен слать `retry:` или комментарии-heartbeat; мгновенное закрытие запускает цикл переподключений.
- [ ] За Cloudflare — добавьте комментарии-heartbeat каждые 15–30 секунд и `Cache-Control: no-cache`; также проверьте, что Rocket Loader/фичи трансформации не трогают SSE-эндпоинт.