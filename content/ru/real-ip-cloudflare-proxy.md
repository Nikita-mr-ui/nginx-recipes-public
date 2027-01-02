---
slug: real-ip-cloudflare-proxy
title: "Nginx за Cloudflare: реальный IP клиента через set_real_ip_from и CF-Connecting-IP"
problem: "Логи, rate limiting и правила allow/deny видят IP edge-сервера Cloudflare вместо реального клиента, потому что Nginx читает только TCP-адрес источника."
tags: ["cloudflare", "real-ip", "proxy", "rate-limit"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-29"
---

## В чём проблема

Когда трафик идёт через Cloudflare, TCP-соединение к вашему origin приходит с IP одного из edge-серверов Cloudflare. Переменные `$remote_addr` и `$binary_remote_addr` содержат именно этот IP, поэтому `limit_req_zone`, `allow`/`deny`, гео-правила и логи приложения видят всех посетителей как несколько адресов Cloudflare. Реальный IP клиента Cloudflare передаёт в заголовке `CF-Connecting-IP`. Nginx нужно указать, каким прокси доверять (`set_real_ip_from`), и из какого заголовка брать адрес (`real_ip_header CF-Connecting-IP`).

## Рабочий конфиг

```nginx
http {
    # Диапазоны Cloudflare — сверяйтесь с https://www.cloudflare.com/ips/
    set_real_ip_from 173.245.48.0/20;
    set_real_ip_from 103.21.244.0/22;
    set_real_ip_from 103.22.200.0/22;
    set_real_ip_from 103.31.4.0/22;
    set_real_ip_from 141.101.64.0/18;
    set_real_ip_from 108.162.192.0/18;
    set_real_ip_from 190.93.240.0/20;
    set_real_ip_from 188.114.96.0/20;
    set_real_ip_from 197.234.240.0/22;
    set_real_ip_from 198.41.128.0/17;
    set_real_ip_from 162.158.0.0/15;
    set_real_ip_from 104.16.0.0/13;
    set_real_ip_from 104.24.0.0/14;
    set_real_ip_from 172.64.0.0/13;
    set_real_ip_from 131.0.72.0/22;

    set_real_ip_from 2400:cb00::/32;
    set_real_ip_from 2606:4700::/32;
    set_real_ip_from 2803:f800::/32;
    set_real_ip_from 2405:b500::/32;
    set_real_ip_from 2405:8100::/32;
    set_real_ip_from 2a06:98c0::/29;
    set_real_ip_from 2c0f:f248::/32;

    # Cloudflare сам выставляет этот заголовок — подделать его через edge нельзя
    real_ip_header CF-Connecting-IP;

    # Ключ rate limit по реальному IP клиента, а не по IP edge Cloudflare
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

    log_format realip '$remote_addr (orig=$realip_remote_addr) - "$request" $status '
                      'cf=$http_cf_connecting_ip';

    server {
        listen 80;
        server_name example.com;

        access_log /var/log/nginx/access.log realip;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            limit_req_status 429;

            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

## Если предпочитаете X-Forwarded-For

`CF-Connecting-IP` проще и надёжнее: пока трафик идёт через Cloudflare, его нельзя подделать. Если обязательно нужен `X-Forwarded-For` (например, перед Nginx стоит ещё один балансировщик), включите рекурсивный разбор, чтобы Nginx шёл по цепочке справа налево и пропускал доверенные прокси:

```nginx
set_real_ip_from 10.0.0.0/8;   # ваш балансировщик + диапазоны Cloudflare выше

real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

Без `real_ip_recursive on` Nginx берёт самый левый адрес в `X-Forwarded-For` — а именно его клиент может подставить сам до того, как запрос дойдёт до Cloudflare.

## Закройте origin от прямого доступа

Если origin доступен по публичному IP напрямую, любой может прислать свой заголовок `CF-Connecting-IP` и подменить `$remote_addr` — обойдя rate limit и IP-allowlist. Закройте порты 80/443 на файрволе origin для всех, кроме диапазонов Cloudflare (из списка выше), и по возможности включите **Authenticated Origin Pulls** (mTLS) в Cloudflare, чтобы Nginx принимал соединения только от Cloudflare.

## Что менять под себя

- **Диапазоны Cloudflare** — периодически обновляйте их по `https://www.cloudflare.com/ips/`; лучше держать в отдельном `include`-файле.
- **`real_ip_header`** — оставляйте `CF-Connecting-IP`, если нет второго прокси-хопа; при нескольких прокси настройте `real_ip_recursive on`.
- **Несколько прокси** (Cloudflare → ваш LB → Nginx) — добавьте адреса балансировщика в `set_real_ip_from`, иначе цепочка замены остановится на нём.
- **Приложение** — передавайте `X-Real-IP $remote_addr` / `X-Forwarded-For` из Nginx или научите приложение доверять `CF-Connecting-IP` напрямую.

## Проверка

```bash
# 1. Проверяем синтаксис и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Прямой запрос: remote_addr равен вашему тестовому клиенту, CF-Connecting-IP отсутствует
curl -H "Host: example.com" http://127.0.0.1/api/

# 3. Имитация edge Cloudflare (сработает только если IP источника доверенный):
#    временно добавьте `set_real_ip_from 127.0.0.1;`, перезагрузите, проверьте, затем уберите
curl -H "Host: example.com" -H "CF-Connecting-IP: 203.0.113.10" http://127.0.0.1/api/
tail -n 1 /var/log/nginx/access.log
# ожидаем: $remote_addr = 203.0.113.10, а $realip_remote_addr = 127.0.0.1
```

## Чек-лист, если реальный IP всё ещё не определяется

- [ ] `set_real_ip_from` не покрывает адрес, с которого реально пришёл запрос — `$remote_addr` остаётся IP прокси. Сравните `$remote_addr` и `$realip_remote_addr` в логе.
- [ ] В `real_ip_header` указан заголовок, который Cloudflare не ставит (например, `X-Real-IP`) — Cloudflare выставляет `CF-Connecting-IP`.
- [ ] Используется `X-Forwarded-For` без `real_ip_recursive on` — Nginx берёт самый левый, подделываемый клиентом адрес.
- [ ] Origin доступен напрямую — злоумышленник может подставить свой `CF-Connecting-IP`; закройте origin файрволом до диапазонов Cloudflare и включите Authenticated Origin Pulls.
- [ ] Rate limit всё ещё складывает всех в одну корзину — проверьте, что ключ зоны `$binary_remote_addr` (а не `$http_x_forwarded_for`), и перезагрузите Nginx после правки.
- [ ] Приложение всё равно логирует IP прокси — Nginx исправил `$remote_addr`, но приложение читает заголовки; передайте `X-Real-IP`/`X-Forwarded-For` или научите его понимать `CF-Connecting-IP`.
- [ ] `nginx -t` падает на `set_real_ip_from` — опечатка в CIDR или директива стоит вне контекста `http`/`server`/`location`.