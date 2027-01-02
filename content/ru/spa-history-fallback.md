---
slug: spa-history-fallback
title: "React/Vue/Angular SPA за Nginx: history fallback и кэш статики"
problem: "При обновлении страницы на /dashboard Nginx отдаёт 404, потому что файла dashboard нет на диске."
tags: ["spa", "react", "try_files", "static"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

SPA использует `history.pushState` и клиентский роутер. При обновлении страницы или прямом переходе на `/dashboard` браузер запрашивает этот путь у Nginx, но физического файла `dashboard` на диске нет. Nginx должен отдать `index.html`, чтобы приложение само разобрало маршрут. При этом хешированную статику из `/assets/` нужно отдавать напрямую и кэшировать.

## Рабочий конфиг

```nginx
server {
    listen 80;
    server_name app.example.com;
    root /var/www/app/dist;
    index index.html;

    # Хешированная статика — кэшируем надолго
    location /assets/ {
        expires 1y;
        try_files $uri =404;
    }

    # index.html не кэшируем, чтобы новые релизы подхватывались сразу
    location = /index.html {
        add_header Cache-Control "no-store";
    }

    # SPA fallback: всё, что не файл — на index.html
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## Если API на том же домене

Если бэкенд на Node.js/Express обслуживает `/api`, объяви его до SPA-fallback:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Что менять под себя

- `root` — путь к собранному `dist` (Vite, Webpack) или `build` (CRA/Next static export).
- Если статика лежит в `/static/` или `/build/`, измени `location /assets/`.
- Не добавляй `try_files ... /index.html` внутрь `location /api/`, иначе несуществующий эндпоинт API вернёт HTML вместо `404`.
- Для WebSocket/SSE на том же домене добавь отдельный `location` с `Upgrade`/`Connection` до `location /`.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Глубокий клиентский маршрут должен вернуть 200 OK (index.html), а не 404
curl -I -H "Host: app.example.com" http://127.0.0.1/dashboard

# 3. Хешированная статика должна отдаваться с долгим immutable-кэшем
curl -I -H "Host: app.example.com" http://127.0.0.1/assets/app.a1b2c3.js
```

## Чек-лист, если всё равно 404 или пустая страница

- [ ] `/api/*` объявлен до `location /`, иначе запросы уйдут в `index.html`.
- [ ] В `try_files` последним аргументом идёт `/index.html` — это внутренний редирект, а не внешний.
- [ ] Проверь, что `/assets/...` реально существует на диске; иначе браузер получит `404` вместо `index.html`.
- [ ] Если сайт в подкаталоге (`/app/`), используй `alias` аккуратно и добавь `base` в конфиг сборщика, а в Nginx — `location /app/ { try_files $uri $uri/ /app/index.html; }`.
- [ ] Заголовок `Content-Type: text/html` для fallback должен отдаваться корректно — при `try_files` Nginx сам подставит MIME по расширению `.html`.