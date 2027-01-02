---
slug: rate-limiting-api
title: "Rate limiting API на Nginx: limit_req, burst и 429"
problem: "Нужно ограничить частоту запросов к API или форме логина, не добавляя middleware в каждое приложение."
tags: ["rate-limit", "security", "api"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## В чём проблема

Nginx умеет ограничивать частоту запросов на уровне `limit_req_zone`. Зона объявляется в контексте `http`, а правило — в `location`. Без `burst` даже короткие легитимные всплески (параллельные запросы браузера) получают отказ, причём по умолчанию это `503 Service Temporarily Unavailable`, а не `429 Too Many Requests`.

## Рабочий конфиг

```nginx
http {
    # 10 запросов в секунду на IP, общая память под зону 10 МБ
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    # Для логина/регистрации — гораздо строже
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;

    server {
        listen 80;
        server_name api.example.com;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            limit_req_status 429;
            limit_req_log_level warn;

            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location = /login {
            limit_req zone=login_limit burst=5 nodelay;
            limit_req_status 429;

            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

## Что менять под себя

- `rate=10r/s` — средняя скорость запросов на один ключ (`$binary_remote_addr` — IP клиента).
- `burst=20 nodelay` — разрешённый всплеск сверх средней скорости; `nodelay` не задерживает запросы в пределах burst, а сразу их пропускает.
- `limit_req_status 429` — возвращать корректный HTTP-код вместо дефолтного `503`.
- Для ключа можно использовать не IP, а API-ключ/токен (например, `$http_x_api_key` или `$cookie_session`), если пользователи сидят за общим NAT.
- Если перед Nginx стоит CDN/балансировщик, `$binary_remote_addr` будет IP прокси. Настрой `set_real_ip_from` и `real_ip_header X-Forwarded-For` (или `CF-Connecting-IP`), чтобы ключом стал реальный IP клиента.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Отправляем 25 быстрых запросов: первые ~21 получают 200 (rate + burst), излишек — 429
for i in $(seq 1 25); do
  curl -s -o /dev/null -w "%{http_code} " -H "Host: api.example.com" http://127.0.0.1/api/
done && echo ""
```

## Чек-лист, если лимит работает не так

- [ ] `limit_req_zone` объявлена только в `http`, но не внутри `server` или `location`.
- [ ] В ответе `429` вместо `503` — проверь `limit_req_status 429;`.
- [ ] Не ставь `burst=0`, иначе обычные браузерные параллельные запросы начнут получать отказы.
- [ ] Помни: `rate` задаётся строкой с единицей (`10r/s`, `5r/m`), а не числом.
- [ ] Если ключ — IP за прокси, без `real_ip` все клиенты попадут в одну зону и быстро заблокируют друг друга.