---
slug: nginx-grafana-reverse-proxy
title: "Grafana за Nginx: reverse proxy с WebSocket (Grafana Live) и корректными редиректами"
problem: "Grafana открывается за Nginx, но после логина редиректит на неверный хост или схему, а Live-панели не обновляются, потому что WebSocket-апгрейд не проксируется."
tags: ["grafana", "reverse-proxy", "websocket", "monitoring"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-29"
---

## В чём проблема

Grafana строит редиректы, ссылки на ассеты и приглашения исходя из настроенного внешнего адреса. За reverse proxy без соответствующих `domain` и `root_url` в `grafana.ini` она продолжает редиректить на `http://localhost:3000` или сваливается на обычный HTTP. Отдельно Grafana Live стримит обновления по WebSocket на `/api/live/ws`: без заголовков `Upgrade` и `Connection` Nginx отвечает `400`/`502`, и Live-панели просто не обновляются. Если Grafana живёт на подпути, добавляется третий слой: `serve_from_sub_path` и слеши в `proxy_pass`.

## Рабочий конфиг

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name grafana.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket Grafana Live (/api/live/ws)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
    }
}
```

Соответствующие настройки в `grafana.ini` (без них редиректы уходят на неправильный URL):

```ini
[server]
domain = grafana.example.com
root_url = https://grafana.example.com/
```

Когда TLS терминируется на Nginx, в `root_url` нужно явно писать `https://` — шаблон по умолчанию `%(protocol)s://%(domain)s:%(http_port)s/` даёт неверную схему и порт.

## Если Grafana на подпути (`/grafana/`)

```nginx
location /grafana/ {
    proxy_pass http://127.0.0.1:3000;   # без слеша в конце: Grafana сама ждёт префикс
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

```ini
[server]
domain = example.com
root_url = https://example.com/grafana/
serve_from_sub_path = true
```

`serve_from_sub_path = true` заставляет Grafana отдавать себя под `/grafana/`, поэтому `proxy_pass` **не должен** срезать префикс. Слеш после `:3000/` убрал бы `/grafana/` и сломал все маршруты.

## Что менять под себя

- **Порт `3000`** — стандартный HTTP-порт Grafana. Если Grafana и Nginx в разных контейнерах, замените `127.0.0.1` на имя сервиса (`grafana:3000`).
- **`domain` / `root_url`** — должны точно совпадать с внешним URL: схема, хост, подпуть и порт (если нестандартный). Это причина №1 ситуации «логин редиректит на localhost».
- **TLS** — терминируйте HTTPS в Nginx, передавайте `X-Forwarded-Proto $scheme` и ставьте `root_url` с `https://`.
- **Grafana Live** — включена по умолчанию (`[live] enabled = true`); если отключена, Live-панели не будут обновляться независимо от Nginx.
- **`proxy_read_timeout 300s`** — держит Live WebSocket дольше стандартных 60 секунд.
- **Keepalive к upstream** — `map` выставляет `Connection: close` для не-WebSocket запросов. Если используете `upstream` с `keepalive`, вынесите `Upgrade`/`Connection` в отдельный `location /api/live/`.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Страница логина: ожидаем 200 или 302 на /login с правильным хостом в Location
curl -I -H "Host: grafana.example.com" http://127.0.0.1/

# 3. WebSocket-апгрейд для Grafana Live: ожидаем 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: grafana.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://127.0.0.1/api/live/ws
```

## Чек-лист, если Grafana плохо работает за Nginx

- [ ] `502 Bad Gateway` — неверный порт (`3000`) или Grafana слушает только `127.0.0.1`, а Nginx в другом контейнере; используйте имя контейнера или бинд на `0.0.0.0`.
- [ ] После логина редирект на `http://localhost:3000` или неверную схему — не обновлены `root_url`/`domain` в `grafana.ini` или отсутствует `X-Forwarded-Proto`.
- [ ] Live-дашборды не обновляются, в DevTools WebSocket `400`/`502` — нет заголовков `Upgrade`/`Connection`; `map` должен быть в контексте `http`, а не внутри `server`.
- [ ] Подпуть: ассеты и ссылки 404 — не включён `serve_from_sub_path = true`, в `root_url` нет `/grafana/` или в `proxy_pass` стоит слеш в конце, срезающий префикс.
- [ ] Цикл логина или куки не сохраняются — несовпадение схемы (`root_url https` при реальном HTTP) или `[security] cookie_secure` включён, а браузер видит HTTP.
- [ ] Большие дашборды рендерятся медленно — включите gzip в `location` Grafana (`gzip on;` с `application/json` в `gzip_types`); в отличие от SSE, буферизация здесь полезна.
- [ ] Grafana Live выключена в конфиге — установите `[live] enabled = true` и перезапустите Grafana.