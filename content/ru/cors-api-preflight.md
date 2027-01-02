---
slug: cors-api-preflight
title: "Настройка CORS в Nginx: правильный OPTIONS preflight без дублей заголовков"
problem: "Браузер блокирует запросы к API из-за CORS, либо Nginx и бэкенд оба добавляют Access-Control-Allow-Origin и вызывают ошибку дублирования."
tags: ["cors", "api", "headers", "options"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## В чём проблема

Перед кросс-доменными запросами `POST`, `PUT`, `DELETE` или запросами с заголовком `Authorization` браузер отправляет предварительный `OPTIONS`-запрос (preflight). Частые ошибки: забытый флаг `always` у `add_header` (из-за чего на ответах `401`/`500` заголовки CORS пропадают, и реальная ошибка маскируется под CORS) или одновременная отправка заголовков от Nginx и бэкенда (`Access-Control-Allow-Origin: *, *`).

## Рабочий конфиг

```nginx
map $http_origin $cors_origin {
    default "";
    "https://example.com"           $http_origin;
    "https://www.example.com"       $http_origin;
    "~^http://localhost(:[0-9]+)?$" $http_origin;
}

server {
    listen 80;
    server_name example.com;

    location /api/ {
        # Отвечаем на preflight OPTIONS прямо на уровне Nginx
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' $cors_origin always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, PATCH, DELETE, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, X-Requested-With' always;
            add_header 'Access-Control-Allow-Credentials' 'true' always;
            add_header 'Access-Control-Max-Age' 86400 always;
            return 204;
        }

        # Скрываем CORS-заголовки бэкенда, чтобы избежать дублирования
        proxy_hide_header 'Access-Control-Allow-Origin';
        proxy_hide_header 'Access-Control-Allow-Credentials';

        add_header 'Access-Control-Allow-Origin' $cors_origin always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

## Что менять под себя

- `map $http_origin $cors_origin` — белый список доменов фронтенда вместо `*`, так как браузеры запрещают `*` при включённом `Access-Control-Allow-Credentials: true`.
- `always` — обязательный флаг для каждого `add_header`, чтобы заголовки CORS отдавались даже при ошибках `400`, `401`, `429` и `500`.
- `proxy_hide_header` — убирает дубли заголовков, если бэкенд (Express `cors()`, FastAPI, Django) тоже выставляет CORS.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Отправляем preflight OPTIONS-запрос (ожидается 204 No Content и Access-Control-Allow-Origin)
curl -i -X OPTIONS \
  -H "Host: example.com" \
  -H "Origin: https://example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: Authorization, Content-Type" \
  http://127.0.0.1/api/
 # 3. Проверяем реальный GET-запрос и убеждаемся, что Access-Control-Allow-Origin встречается ровно 1 раз (без дублей от бэкенда)
curl -sI -H "Host: example.com" -H "Origin: https://example.com" http://127.0.0.1/api/ | grep -i "access-control-"
```

## Чек-лист, если CORS всё равно не работает

- [ ] Ошибка CORS появляется только когда бэкенд отвечает `401` или `500` — не указан параметр `always` в `add_header`.
- [ ] В консоли браузера ошибка `multiple values '..., ...'` — бэкенд тоже шлёт заголовки; добавь `proxy_hide_header`.
- [ ] Используется `Access-Control-Allow-Origin: *` вместе с `Access-Control-Allow-Credentials: true` — браузеры блокируют такую комбинацию, используй `map` как в примере.
- [ ] Блок `map` вставлен внутрь `server` вместо `http` — директива `map` работает только в контексте `http`.