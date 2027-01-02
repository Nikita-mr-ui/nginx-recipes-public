---
slug: docker-dynamic-upstream
title: "Nginx + Docker: контейнер сменил IP, а Nginx шлёт трафик на старый"
problem: "После перезапуска контейнера бэкенд получает новый IP, а Nginx продолжает ходить на старый и отдаёт 502."
tags: ["docker", "proxy_pass", "resolver"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

При статическом `proxy_pass` Nginx резолвит имя хоста один раз при старте или `reload` и держит IP в памяти. Если Docker-контейнер пересоздали, он получил новый IP, а Nginx всё ещё шлёт запросы на старый адрес — в лучшем случае это `502 Bad Gateway`, в худшем — трафик уходит в чужой контейнер, занявший старый IP.

## Рабочий конфиг

```nginx
events {}

http {
    # Встроенный DNS Docker в пользовательской сети
    resolver 127.0.0.11 valid=10s ipv6=off;
    resolver_timeout 5s;

    server {
        listen 80;

        location / {
            # Переменная заставляет Nginx резолвить имя на лету
            set $backend app:8080;
            proxy_pass http://$backend;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

## Современный вариант (Nginx 1.27.3+)

В свежих версиях Nginx OSS появился параметр `resolve` прямо в `upstream` — без переменных и `set`:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
resolver_timeout 5s;

upstream app_backend {
    zone app_backend 64k;
    server app:8080 resolve;
}

server {
    listen 80;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

## Что менять под себя

- `app:8080` — имя сервиса в `docker-compose.yml` и внутренний порт контейнера.
- `valid=10s` — TTL кэша DNS; 5–10 секунд — разумный баланс.
- `ipv6=off` — убери, если сеть Docker использует IPv6.
- В варианте с переменной не добавляй путь после `$backend` (например, `/api`), иначе Nginx перестанет корректно склеивать URI.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Пересоздаём контейнер (получает новый IP) и убеждаемся, что 200 OK приходит без reload Nginx
docker compose up -d --force-recreate app && sleep 11 && curl -I http://localhost/
```

## Чек-лист, если всё равно 502

- [ ] Забыт `resolver` — Nginx упадёт с `no resolver defined to resolve`.
- [ ] Остался статический `proxy_pass` — IP закэшируется при старте.
- [ ] Контейнеры в разных сетях — проверь `docker inspect`, что Nginx и бэкенд в одной user-defined сети.
- [ ] Nginx в `network_mode: host` — адрес `127.0.0.11` там недоступен, нужен DNS хоста.
- [ ] В Kubernetes вместо `127.0.0.11` указывай IP кластерного DNS (обычно `10.96.0.10`).