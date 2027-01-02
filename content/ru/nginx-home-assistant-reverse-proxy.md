---
slug: nginx-home-assistant-reverse-proxy
title: "Home Assistant за Nginx: исправление 400 Bad Request через trusted_proxies и проксирование WebSocket /api/websocket"
problem: "Home Assistant возвращает 400 Bad Request за Nginx или интерфейс открывается, но остаётся «Disconnected», потому что WebSocket /api/websocket не проксируется."
tags: ["home-assistant", "reverse-proxy", "websocket", "trusted-proxies", "400"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## В чём проблема

Home Assistant отклоняет запросы, приходящие через reverse proxy, если явно не указать, что этому прокси можно доверять. Симптомы бывают двух разных типов:

- **`400: Bad Request`** — Home Assistant видит `X-Forwarded-For` от адреса, которого нет в `trusted_proxies`. Тогда отклоняется каждый запрос через Nginx ещё до попадания в интерфейс.
- **Интерфейс открывается, но остаётся «Disconnected» / пустым** — HTTP-часть работает, но фронтенд открывает WebSocket на `/api/websocket`. Без заголовков `Upgrade` и `Connection` и HTTP/1.1 рукопожатие не проходит.

Есть и третья ловушка: Home Assistant **не поддерживает работу из подпути** (`/ha/`). Он должен находиться в корне собственного hostname.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream homeassistant {
    server 127.0.0.1:8123;
}

server {
    listen 80;
    listen [::]:80;
    server_name ha.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name ha.example.com;

    ssl_certificate     /etc/letsencrypt/live/ha.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ha.example.com/privkey.pem;

    # Бэкапы, медиа, загрузки add-on'ов
    client_max_body_size 512m;

    # HSTS (раскомментируйте, когда HTTPS заработает на всех поддоменах)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://homeassistant;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket-апгрейд для фронтенда (покрывает и /api/websocket)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Поток состояния в реальном времени — долгоживущий
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        proxy_buffering off;
    }

    # Явный блок для WebSocket-эндпоинта HA (необязательно, но нагляднее)
    location /api/websocket {
        proxy_pass http://homeassistant/api/websocket;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        proxy_buffering off;
    }
}
```

## Научите Home Assistant доверять прокси

Добавьте в `configuration.yaml` (отступы важны — ключи должны быть под `http:`):

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
    - ::1
    # Если Nginx работает в Docker, добавьте IP или подсеть его контейнера:
    # - 172.30.33.0/24
```

Затем **перезапустите** Home Assistant (простой перезагрузки YAML для HTTP-настроек недостаточно).

Чтобы узнать точный адрес, которому нужно доверять, посмотрите лог Home Assistant — там будет строка вида:

```text
A request from a reverse proxy was received from 172.30.33.2, but your HTTP integration is not set-up for reverse proxies
```

Этот адрес (или его подсеть) и нужно добавить в `trusted_proxies`.

### В новых версиях Home Assistant (2026.8+)

То же самое можно задать в интерфейсе: **Настройки → Система → Сеть → HTTP-сервер → Обратный прокси**. Включите «Доверять X-Forwarded-For», добавьте адрес или подсеть прокси в доверенные, сохраните и перезапустите. Ключи YAML остаются валидными и переносимы между версиями.

## Что менять под себя

- **`server_name`** и **`ssl_certificate` / `ssl_certificate_key`** — ваш домен и пути к сертификатам.
- **`upstream homeassistant`** — `127.0.0.1:8123` для локального HA или имя контейнера/сервиса (`homeassistant:8123`), если Nginx работает в Docker в той же сети.
- **`trusted_proxies`** — должен содержать IP, который Home Assistant видит как TCP-пира, то есть адрес Nginx. Подсеть (`172.30.33.0/24`) удобна, если IP прокси может меняться.
- **`proxy_read_timeout` / `proxy_send_timeout`** — WebSocket HA может простаивать долго; стандартные 60s обрывают поток, и интерфейс показывает «disconnected». `86400s` — распространённое значение.
- **`client_max_body_size`** — увеличьте, если загружаете большие бэкапы или медиа; стандартного 1m для многих сценариев HA мало.
- **Без подпути** — не размещайте Home Assistant под `/ha/`; дайте ему отдельный hostname и корень.
- **`X-Forwarded-Proto $scheme`** — нужен, когда TLS терминируется на Nginx, иначе HA генерирует ссылки `http://`.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Прямой запрос с заголовком прокси НЕ должен возвращать 400
#    (200 или 302 означают, что прокси доверенный)
curl -I -H "Host: ha.example.com" -H "X-Forwarded-For: 203.0.113.10" https://ha.example.com/

# 3. WebSocket-рукопожатие для /api/websocket: ожидаем 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: ha.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://ha.example.com/api/websocket

# 4. В браузере: откройте UI, затем DevTools → Network → фильтр WS.
#    Соединение /api/websocket должно оставаться открытым (статус 101),
#    а интерфейс — показывать живые обновления состояния вместо «Disconnected».
```

## Чек-лист, если всё ещё не работает

- [ ] **400 Bad Request на каждой странице** — отсутствует `use_x_forwarded_for: true`, `trusted_proxies` не содержит IP прокси, или сломан отступ в YAML (ключи должны быть под `http:`).
- [ ] **400 остаётся после правки `configuration.yaml`** — Home Assistant не перезапущен; HTTP-настройки требуют полного перезапуска.
- [ ] **Неверный IP в `trusted_proxies`** — найдите в логе HA строку «A request from a reverse proxy was received from …» и добавьте этот адрес или его подсеть.
- [ ] **UI открывается, но пишет «Disconnected»** — нет заголовков `Upgrade`/`Connection`, `proxy_http_version` не `1.1`, или `location /api/websocket` не проксируется.
- [ ] **WebSocket отваливается примерно через 60 секунд** — стандартный `proxy_read_timeout` равен 60s; поднимите его (например, до `86400s`) в проксирующем `location`.
- [ ] **502 Bad Gateway** — Nginx не может достучаться до HA на `8123`; проверьте адрес upstream или Docker-сеть.
- [ ] **Редиректы или ссылки ведут на `http://`** — отсутствует `X-Forwarded-Proto $scheme` или неверно настроен external URL в HA.
- [ ] **Ничего не работает под `/ha/`** — Home Assistant не поддерживает подпуть; дайте ему отдельный hostname в корне.
- [ ] **`nginx -t` падает на `Connection`** — блок `map $http_upgrade $connection_upgrade` должен быть в контексте `http`, а не внутри `server`.