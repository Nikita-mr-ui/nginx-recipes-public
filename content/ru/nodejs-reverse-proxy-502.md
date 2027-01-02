---
slug: nodejs-reverse-proxy-502
title: "Nginx + Node.js/Express: reverse proxy и причины 502 Bad Gateway"
problem: "Express-приложение работает локально, но за Nginx отдаёт 502 Bad Gateway или connection refused."
tags: ["nodejs", "express", "reverse-proxy", "502"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

502 значит, что Nginx не смог получить валидный ответ от upstream. Для Node.js это почти всегда: приложение слушает `127.0.0.1` вместо `0.0.0.0` (в контейнере), не тот порт, `localhost` резолвится в IPv6 `::1`, а Node слушает только IPv4, или процесс просто упал.

## Рабочий конфиг

```nginx
upstream node_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
    }
}
```

## Если Node.js в Docker

Используй имя сервиса и убедись, что Express слушает `0.0.0.0`:

```js
app.listen(3000, '0.0.0.0');
```

```nginx
upstream node_app {
    server api:3000;
    keepalive 32;
}
```

## Что менять под себя

- `3000` — внутренний порт Node.js.
- `keepalive 32` — переиспользование соединений к бэкенду.
- В Docker не используй `127.0.0.1`: внутри контейнера nginx это он сам, а не другой контейнер.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Убеждаемся, что бэкенд отвечает напрямую, затем что Nginx проксирует его с 200 OK
curl -I http://127.0.0.1:3000 && curl -I -H "Host: app.example.com" http://127.0.0.1/
```

## Чек-лист, если всё равно 502

- [ ] Проверь, что Node слушает нужный интерфейс: `ss -tlnp | grep 3000` или `netstat`.
- [ ] `curl -I http://127.0.0.1:3000` с той же машины/контейнера.
- [ ] В логах Nginx: `connect() failed (111: Connection refused)` — бэкенд не слушает; `upstream prematurely closed` — приложение падает.
- [ ] Не используй `localhost` в `proxy_pass`, если Node слушает только IPv4 — пиши `127.0.0.1`.