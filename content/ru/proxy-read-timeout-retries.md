---
slug: proxy-read-timeout-retries
title: "proxy_read_timeout: почему 504 ждёт в два раза дольше и запрос уходит на два бэкенда"
problem: "При timeout 3s пользователь получает 504 через 6s, а медленный GET выполняется на обоих upstream-серверах."
tags: ["timeout", "upstream", "proxy_read_timeout"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

По умолчанию у Nginx стоит `proxy_next_upstream error timeout`. Если первый бэкенд не ответил за `proxy_read_timeout`, Nginx считает это ошибкой и повторяет запрос на втором сервере в `upstream`. Идемпотентные методы (`GET`, `LOCK`, `PATCH`) по умолчанию могут повторяться, а `POST` — нет. В результате таймаут складывается: 3s на первом + 3s на втором = 6s, а медленный GET успевает выполниться на обоих бэкендах.

## Рабочий конфиг

```nginx
upstream api {
    server 10.0.0.11:3000 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=10s;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://api;
        proxy_connect_timeout 3s;
        proxy_read_timeout 10s;

        # Повторяем только при ошибке соединения, без таймаутов
        proxy_next_upstream error;
    }

    # Отдельный маршрут для заведомо долгих запросов
    location /slow {
        proxy_pass http://api;
        proxy_connect_timeout 3s;
        proxy_read_timeout 60s;
        proxy_next_upstream error;
    }
}
```

## Полезный лог-формат для диагностики

```nginx
log_format upstream_timing '$request_method $request_uri $status '
    'total=$request_time upstream=[$upstream_addr] '
    'times=[$upstream_response_time] codes=[$upstream_status]';

access_log /var/log/nginx/access.log upstream_timing;
```

Если в `$upstream_addr` два IP через запятую, значит запрос уже уходил на два бэкенда. В `$upstream_status` при этом будут `504, 504`.

## Что менять под себя

- `proxy_next_upstream error;` — убери `timeout`, если не хочешь дублировать медленные запросы на соседний сервер.
- `proxy_read_timeout` — это таймаут простоя между чтениями ответа, а не общее время генерации ответа. Пока бэкенд присылает данные, таймер сбрасывается (важно для SSE и стриминга).
- `proxy_connect_timeout` — сколько ждать TCP-соединения с бэкендом.
- `max_fails` и `fail_timeout` — параметры пассивного health-check: сколько ошибок и на какой срок выводить сервер из пула.
- Если нужны ретраи по таймауту для идемпотентных GET, добавляй `timeout` осознанно и помни про удвоение времени ожидания.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Измеряем общее время ответа на медленном эндпоинте (должно быть 1× proxy_read_timeout, не 2×)
curl -o /dev/null -s -w "HTTP %{http_code} in %{time_total}s\n" -H "Host: api.example.com" http://127.0.0.1/slow

# 3. Проверяем access.log: запрос должен обслужить только один upstream IP
tail -n 1 /var/log/nginx/access.log
```

## Чек-лист, если 504 всё равно странный

- [ ] 504 приходит ровно через 2× `proxy_read_timeout` — смотри `$upstream_addr` и `proxy_next_upstream`.
- [ ] POST не повторяется по умолчанию — это защита от дублей; для идемпотентных запросов поведение можно изменить через `proxy_next_upstream`.
- [ ] Нет ответа вообще до 504 — проверь, не молчит ли бэкенд до отправки заголовков (таймаут срабатывает именно на простое чтения).
- [ ] Долгий ответ с периодическими данными не должен резаться по `proxy_read_timeout`, но может упираться в `send_timeout` при медленном клиенте.
- [ ] Если стоит балансировщик или CDN перед Nginx, у них свои таймауты — проверь и их тоже.