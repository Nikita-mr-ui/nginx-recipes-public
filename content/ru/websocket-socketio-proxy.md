---
slug: websocket-socketio-proxy
title: "WebSocket и Socket.io за Nginx: проксирование без обрывов"
problem: "Socket.io подключается, но соединение постоянно переподключается или падает с 400/502 через Nginx."
tags: ["websocket", "socketio", "proxy"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

По умолчанию Nginx проксирует запросы как HTTP/1.0 и не передаёт заголовки `Upgrade` и `Connection`. Socket.io сначала устанавливает соединение через HTTP long-polling, а затем пытается перейти на WebSocket. Без правильных заголовков апгрейд не проходит, и клиент либо бесконечно переподключается, либо получает ошибки `400`/`502`.

## Рабочий конфиг

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream ws_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name app.example.com;

    location /socket.io/ {
        proxy_pass http://ws_app;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location / {
        proxy_pass http://ws_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Connection "";
    }
}
```

## Если используется чистый WebSocket без Socket.io

Укажи свой путь (например, `/ws`) и оставь те же заголовки:

```nginx
location /ws {
    proxy_pass http://ws_app;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;
}
```

## Что менять под себя

- `/socket.io/` — путь Socket.io по умолчанию. Если на клиенте задан свой `path`, поменяй `location` на него.
- `proxy_read_timeout 3600s` — чтобы idle-соединение WebSocket не рвалось дефолтным таймаутом в 60 секунд.
- В Docker вместо `127.0.0.1:3000` используй имя сервиса и порт контейнера (`api:3000`).
- Для Socket.io лучше оставить fallback на polling: не форсируй `transports: ['websocket']` на клиенте без необходимости.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Отправляем настоящий WebSocket Upgrade handshake (ожидается HTTP/1.1 101 Switching Protocols)
curl -i -N \
  -H "Host: app.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://127.0.0.1/socket.io/
```

## Чек-лист, если не работает

- [ ] В DevTools → Network статус соединения должен быть `101 Switching Protocols`, а не `200`.
- [ ] Блок `map` должен находиться в контексте `http`, а не внутри `server`.
- [ ] Ошибка `400` обычно означает отсутствие `Upgrade` или неверный `Host`.
- [ ] Если перед Nginx стоит CDN (Cloudflare и т.п.), убедись, что WebSocket включён.
- [ ] Проверь, что бэкенд слушает все интерфейсы (`0.0.0.0`) или правильный IP, а не только `localhost` при IPv6/IPv4 рассинхроне.