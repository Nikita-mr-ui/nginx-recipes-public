---
slug: nginx-portainer-reverse-proxy
title: "Portainer за Nginx: HTTPS reverse proxy с WebSocket-консолью и большими стеками"
problem: "Portainer работает через Nginx, пока не откроешь консоль контейнера (WebSocket падает) или не загрузишь большой стек (413), а логин иногда редиректит на порт 9000."
tags: ["portainer", "docker", "reverse-proxy", "websocket"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-29"
---

## В чём проблема

UI Portainer — это SPA, общающееся со своим API на том же origin. Консоль контейнера и живой редактор стека используют WebSocket-соединения — без проксирования `Upgrade`/`Connection` Nginx отвечает `400`/`502`, и консоль не подключается. Стандартный `client_max_body_size 1m` ломает импорт стеков, загрузку шаблонов и восстановление из бэкапа с ошибкой `413`. А поскольку Portainer слушает два порта — `9000` для обычного HTTP и `9443` для встроенного HTTPS, — проксирование на неправильную схему даёт `502` или ошибку SSL-рукопожатия.

## Рабочий конфиг

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name portainer.example.com;

    # Загрузка стеков / шаблонов и восстановление бэкапов
    client_max_body_size 100m;

    location / {
        # Обычный HTTP-порт Portainer (9000).
        # Если используется встроенный TLS, смотрите вариант с 9443 ниже.
        proxy_pass http://127.0.0.1:9000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Консоль контейнера и живой редактор стека используют WebSocket
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

## Если Portainer использует встроенный HTTPS (9443)

```nginx
location / {
    proxy_pass https://127.0.0.1:9443;
    proxy_http_version 1.1;
    proxy_ssl_verify off;   # самоподписанный сертификат внутри Docker-сети

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    proxy_read_timeout 3600s;
}
```

Сочетайте `https://` в `proxy_pass` с портом `9443`, а `http://` — с `9000`: схема и порт должны совпадать, иначе Portainer ответит ошибкой TLS или откажется принимать обычный запрос.

## Что менять под себя

- **Порт и схема** — `http://127.0.0.1:9000` для обычного HTTP; `https://127.0.0.1:9443` плюс `proxy_ssl_verify off` (или доверенный сертификат) для встроенного TLS.
- **Сеть Docker** — если Nginx тоже в контейнере, `127.0.0.1` указывает на сам Nginx. Используйте имя сервиса и порт (`portainer:9000`).
- **`client_max_body_size 100m`** — ставьте больше самого большого стека, шаблона или бэкапа.
- **`proxy_read_timeout 3600s`** — чтобы длинные интерактивные сессии консоли не обрывались на стандартных 60 секундах.
- **Подпуть (`/portainer/`)** — запустите Portainer с `--base-url /portainer` (например, `command: --base-url /portainer` в compose) и проксируйте `location /portainer/ { proxy_pass http://127.0.0.1:9000; }` без срезания префикса.
- **TLS** — терминируйте HTTPS на Nginx, передавайте `X-Forwarded-Proto $scheme` и сохраняйте заголовок `Host`; иначе генерируемые ссылки и редиректы будут указывать на внутренний порт.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. UI: ожидаем 200 (страница логина) или 302 на /, но не 502
curl -I -H "Host: portainer.example.com" http://127.0.0.1/

# 3. WebSocket-рукопожатие: откройте DevTools -> Network -> фильтр WS,
#    затем откройте консоль контейнера в UI.
#    Запрос WS должен вернуть 101 Switching Protocols вместо 400/502.
```

## Чек-лист, если Portainer всё равно не работает через Nginx

- [ ] `502 Bad Gateway` — неверный порт или схема: Portainer на `9000` это обычный HTTP, `9443` — HTTPS. `proxy_pass` должен совпадать; для самоподписанного 9443 добавьте `proxy_ssl_verify off;`.
- [ ] Консоль пишет «unable to connect», а в DevTools WS `400` — нет заголовков `Upgrade`/`Connection` или блок `map` находится внутри `server` вместо `http`.
- [ ] Импорт стека, загрузка шаблона или восстановление бэкапа возвращают `413` — `client_max_body_size` всё ещё на дефолтном 1 МБ.
- [ ] Логин редиректит на `:9000` или неверный хост — не передан заголовок `Host` (`proxy_set_header Host $host;`) или Portainer открыт по старой закладке на внутренний порт.
- [ ] Пустая страница на подпути — Portainer не запущен с `--base-url`; SPA всё ещё запрашивает ассеты от `/`.
- [ ] Nginx и Portainer в разных Docker-сетях — `127.0.0.1` указывает на контейнер самого Nginx; используйте имя сервиса Portainer.
- [ ] Консоль отключается после простоя — стандартный `proxy_read_timeout` 60s; поднимите его в `location` Portainer.
- [ ] Ссылки или редиректы указывают на `http://` за TLS — отсутствует `X-Forwarded-Proto $scheme`.