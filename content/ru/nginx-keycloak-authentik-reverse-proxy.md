---
slug: nginx-keycloak-authentik-reverse-proxy
title: "Keycloak и Authentik за Nginx: identity provider, WebSocket и прокси-заголовки"
problem: "Keycloak или Authentik работают напрямую, но за Nginx редиректы ведут на неверный хост/схему, WebSocket-консоли или Outposts не подключаются, либо запросы отклоняются с 400 из-за отсутствия forwarded-заголовков."
tags: ["keycloak", "authentik", "reverse-proxy", "websocket", "oidc", "sso"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## В чём проблема

Keycloak и Authentik — это identity provider’ы: они строят редиректы, cookie-домены и WebSocket-эндпоинты исходя из хоста и схемы, которые видят. За Nginx ломается сразу несколько вещей:

- **Неверный хост или схема в редиректах** — без `X-Forwarded-Proto` и `X-Forwarded-Host` Keycloak редиректит на `http://localhost:8080`, а Authentik генерирует URL со смешанным контентом.
- **WebSocket не работает** — админ-консоль Keycloak и связь с Outpost’ами Authentik используют WebSocket. Без `Upgrade`/`Connection` и HTTP/1.1 рукопожатие не проходит.
- **400 Bad Request** — Authentik игнорирует `X-Forwarded-*` от недоверенных прокси; Keycloak может отклонять запросы, если не включён `proxy-headers`.
- **502 с `upstream sent too big header`** — OIDC/JWT-токены и сессионные cookie в `Set-Cookie`/`Location` часто не умещаются в стандартные 4–8 КБ буферы прокси.
- **Несовпадение контекстного пути** — если Keycloak отдаётся под `/auth`, прокси должен выставлять `X-Forwarded-Prefix` или Keycloak нужно запускать с `KC_HTTP_RELATIVE_PATH=/auth`.
- **Большие тела запросов** — экспорт админки, импорт realm’ов и token-запросы могут превышать стандартный лимит 1 МБ.

## Рабочий конфиг для Keycloak (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream keycloak {
    server 127.0.0.1:8080;
}

server {
    listen 80;
    listen [::]:80;
    server_name auth.example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name auth.example.com;

    ssl_certificate     /etc/letsencrypt/live/auth.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.example.com/privkey.pem;

    # Импорт realm’ов, экспорт админки
    client_max_body_size 100m;

    # Длинные OIDC/JWT-заголовки и сессионные cookie
    proxy_buffer_size          16k;
    proxy_buffers              4 32k;
    proxy_busy_buffers_size    64k;

    location / {
        proxy_pass http://keycloak;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # WebSocket админ-консоли Keycloak
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
    }
}
```

Запускайте Keycloak с правильными proxy-настройками:

```bash
# Keycloak 26+ (рекомендуется)
kc.sh start --hostname=https://auth.example.com --proxy-headers=xforwarded

# Старые версии: KC_PROXY=edge и KC_HOSTNAME
```

Если Keycloak отдаётся под контекстным путём (`/auth`), задайте `KC_HTTP_RELATIVE_PATH=/auth` и проксируйте без срезания префикса:

```nginx
location /auth/ {
    proxy_pass http://127.0.0.1:8080;   # без слеша в конце
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Prefix /auth;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

## Рабочий конфиг для Authentik (Nginx 1.26 / 1.27+)

Authentik использует WebSocket для связи с Outpost’ами и требует, чтобы прокси был доверенным через `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream authentik {
    server 127.0.0.1:9443;
    keepalive 10;
}

server {
    listen 80;
    listen [::]:80;
    server_name sso.example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name sso.example.com;

    ssl_certificate     /etc/letsencrypt/live/sso.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sso.example.com/privkey.pem;

    # Статика, фоны flow’ов, экспорты
    client_max_body_size 100m;

    # Длинные OIDC/JWT-заголовки и сессионные cookie
    proxy_buffer_size          16k;
    proxy_buffers              4 32k;
    proxy_busy_buffers_size    64k;

    location / {
        proxy_pass https://authentik;
        proxy_http_version 1.1;

        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $http_host;

        # WebSocket Outpost’ов Authentik
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

Если Authentik работает за ещё одним прокси или в Docker, убедитесь, что адрес прокси входит в `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`:

```env
AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS=127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
```

Если Authentik отдаётся под подпутём (`AUTHENTIK_WEB__PATH=/authentik`), проксируйте без срезания префикса и выставляйте `X-Forwarded-Prefix`:

```nginx
location /authentik/ {
    proxy_pass https://authentik;
    proxy_http_version 1.1;

    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Prefix /authentik;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

## Что менять под себя

- **Порт `upstream`** — Keycloak по умолчанию `8080` (или `8443` для HTTPS); Authentik — `9443` для HTTPS-листенера. В Docker замените `127.0.0.1` на имя сервиса (`keycloak:8080`, `authentik:9443`).
- **`ssl_certificate` / `ssl_certificate_key`** — ваши файлы сертификатов.
- **`client_max_body_size`** — увеличьте под импорт realm’ов, экспорт админки и большие token-запросы; 100m — безопасный старт.
- **`proxy_buffer_size` / `proxy_buffers` / `proxy_busy_buffers_size`** — выставьте `16k` / `4 32k` / `64k`, чтобы длинные OIDC/JWT-заголовки и сессионные cookie помещались; дефолтные 4–8 КБ дают 502 с `upstream sent too big header`.
- **`Host` vs `$http_host`** — документация Authentik рекомендует `Host $http_host`, чтобы сохранять нестандартные порты. Keycloak обычно работает с `Host $host`, но добавляйте `X-Forwarded-Host $host` для корректных редиректов.
- **`X-Forwarded-Proto`** — обязателен, когда TLS терминируется на Nginx; без него оба IdP генерируют `http://`-URL.
- **WebSocket** — и Keycloak (админ-консоль), и Authentik (Outposts) требуют `proxy_http_version 1.1` плюс заголовки `Upgrade`/`Connection`. Блок `map` должен быть в контексте `http`.
- **Proxy-режим Keycloak** — запускайте с `--proxy-headers=xforwarded` (Keycloak 26+), чтобы он доверял `X-Forwarded-*` от Nginx.
- **Доверенные прокси Authentik** — добавьте исходный IP/подсеть прокси в `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`; иначе forwarded-заголовки игнорируются и вы получаете 400 или бесконечную загрузку.
- **Контекстные пути** — если Keycloak под `/auth`, используйте `KC_HTTP_RELATIVE_PATH=/auth` и `X-Forwarded-Prefix /auth`; для Authentik — `AUTHENTIK_WEB__PATH=/authentik` и `X-Forwarded-Prefix /authentik`.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Keycloak: страница логина должна использовать публичный хост и https в редиректах
curl -I https://auth.example.com/realms/master/protocol/openid-connect/auth?client_id=admin-cli
# Заголовок Location должен начинаться с https://auth.example.com/

# 3. Keycloak WebSocket: подключение админ-консоли
curl -i -N --max-time 5 \
  -H "Host: auth.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://auth.example.com/realms/master/protocol/openid-connect/logout

# 4. Authentik: страница логина и статика загружаются по https
curl -I https://sso.example.com/
curl -I https://sso.example.com/static/dist/assets/images/flow_background.jpg

# 5. Authentik WebSocket: подключение Outpost’а
curl -i -N --max-time 5 \
  -H "Host: sso.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://sso.example.com/ws/client/

# 6. Проверяем логи Authentik на "no upgrade available" или ошибки Host
docker compose logs server | tail -n 50
```

## Чек-лист, если что-то всё ещё не работает

- [ ] **Keycloak редиректит на `http://localhost:8080`** — запустите Keycloak с `--proxy-headers=xforwarded` (или `KC_PROXY=edge`) и убедитесь, что заданы `X-Forwarded-Proto $scheme` / `X-Forwarded-Host $host`.
- [ ] **WebSocket админ-консоли Keycloak не работает** — отсутствуют `proxy_http_version 1.1` и заголовки `Upgrade`/`Connection`, или `map` находится внутри `server`.
- [ ] **Keycloak под `/auth` отдаёт 404** — не задан `KC_HTTP_RELATIVE_PATH=/auth` или отсутствует `X-Forwarded-Prefix /auth`.
- [ ] **Authentik возвращает 400 или показывает бесконечную загрузку** — IP прокси не входит в `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`, поэтому forwarded-заголовки игнорируются.
- [ ] **Outposts Authentik отключаются / “no upgrade available”** — отсутствуют WebSocket-заголовки или `proxy_http_version` не 1.1.
- [ ] **Authentik редиректит на `https://authentik` вместо публичного хоста** — отсутствует или перезаписан `Host $http_host`; оставляйте `proxy_set_header Host $http_host;`.
- [ ] **Authentik под подпутём отдаёт 404 на ассеты** — `AUTHENTIK_WEB__PATH` и `X-Forwarded-Prefix` не согласованы, или в `proxy_pass` есть слеш в конце, срезающий префикс.
- [ ] **413 при импорте realm’а / token-запросе** — `client_max_body_size` всё ещё 1m; поднимите его в локации IdP.
- [ ] **502 с `upstream sent too big header while reading response header from upstream`** — OIDC/JWT-токены и сессионные cookie не умещаются в стандартные буферы; добавьте `proxy_buffer_size 16k; proxy_buffers 4 32k; proxy_busy_buffers_size 64k;` в server-блок.
- [ ] **502 Bad Gateway** — неверный порт upstream или IdP недоступен с прокси (имя сервиса в Docker vs `127.0.0.1`).