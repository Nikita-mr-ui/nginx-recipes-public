---
slug: upstream-prematurely-closed-connection
title: "Nginx 502: upstream prematurely closed connection while reading response header"
problem: "Nginx возвращает периодические 502 Bad Gateway с ошибкой 'upstream prematurely closed connection', потому что переиспользует keepalive-соединение, которое бэкенд уже закрыл."
tags: ["502", "upstream", "keepalive", "nodejs", "gunicorn", "php-fpm", "go"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## В чём проблема

Строка в `error.log` выглядит так:

```text
upstream prematurely closed connection while reading response header from upstream
```

Nginx установил TCP-соединение с бэкендом, отправил запрос, и бэкенд закрыл сокет **до того, как отправил полный заголовок ответа**. За этим стоят две совершенно разные ситуации:

1. **Бэкенд реально упал или был убит** — OOM, необработанное исключение, таймаут воркера, перезапуск при деплое.
2. **Гонка keepalive** — Nginx держит простаивающие соединения в пуле дольше, чем бэкенд. Когда запрос уходит в соединение, которое бэкенд *уже* решил закрыть, сокет получает reset. Это самая частая причина *периодических* 502, которые исчезают после повтора.

Второй случай специфичен для каждого стека, потому что idle-таймауты у них разные:

- **Node.js** — `server.keepAliveTimeout` по умолчанию **5 секунд**.
- **Gunicorn** — `--keep-alive` по умолчанию **2 секунды**.
- **PHP-FPM** с `fastcgi_keep_conn off` закрывает соединение после каждого ответа.
- **Go** — `http.Server.IdleTimeout` по умолчанию **0 (без лимита)**, но внешний балансировщик часто закрывает раньше.

Если `keepalive_timeout` в Nginx больше idle-таймаута бэкенда, гонка гарантирована при низком трафике. Решение — сделать так, чтобы **Nginx всегда закрывал простаивающие соединения первым**, либо отключить keepalive для этого upstream.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

```nginx
upstream app_backend {
    server 127.0.0.1:3000;
    keepalive 32;
    keepalive_timeout 15s;     # Nginx закрывает idle-соединения через 15 с
    keepalive_requests 1000;
}

server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    server_tokens off;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Обязательно для upstream keepalive: очищаем Connection
        proxy_set_header Connection "";

        # Повтор на новом соединении, если пуловое оказалось закрытым
        proxy_next_upstream error timeout http_502;
        proxy_next_upstream_tries 2;

        # Полезно для диагностики гонки keepalive
        proxy_socket_keepalive on;
    }
}
```

### Idle-таймаут бэкенда должен быть больше, чем у Nginx

Правило: **idle-таймаут бэкенда > `keepalive_timeout` в Nginx**.

**Node.js / Express**

```js
const server = app.listen(3000);
server.keepAliveTimeout = 65000;   // 65 с, больше 15 с в Nginx
server.headersTimeout = 66000;     // должен быть > keepAliveTimeout
```

**Gunicorn**

```bash
gunicorn app:app --keep-alive 65 --timeout 120
```

**Go**

```go
srv := &http.Server{
    Addr:        ":3000",
    IdleTimeout: 65 * time.Second,
}
```

**PHP-FPM**

Если ваш FPM-пул не поддерживает постоянные соединения надёжно, **не** включайте upstream keepalive для этого upstream — просто уберите директиву `keepalive` из блока `upstream` для PHP (или уберите сам `upstream`):

```nginx
upstream php_backend {
    server unix:/run/php/php8.2-fpm.sock;
    # без директивы keepalive: одно соединение на запрос, гонки нет
}
```

## Что менять под себя

- **`keepalive_timeout 15s`** — держите **меньше** idle-таймаута бэкенда. 10–15 с — безопасный дефолт для Node/Gunicorn/Go.
- **`keepalive 32`** — число простаивающих соединений в кэше на воркер; настраивайте под конкурентность, это не лечит саму гонку.
- **`proxy_next_upstream error timeout http_502`** — повторяет запрос, попавший в протухшее соединение. `POST` по умолчанию не повторяется; добавляйте `non_idempotent` только если ваш API безопасно ретраить.
- **`proxy_socket_keepalive on`** — включает TCP keepalive-пробы на сокете upstream, помогая обнаруживать мёртвых пиров.
- **Настройки бэкенда** — `server.keepAliveTimeout` (Node), `--keep-alive` (Gunicorn), `IdleTimeout` (Go) должны быть **больше** `keepalive_timeout` в Nginx.
- **PHP-FPM** — если `fastcgi_keep_conn` выключен, не добавляйте `keepalive` в PHP-upstream, чтобы полностью избежать гонки.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Считаем два вида 502 в error.log
grep -c "prematurely closed" /var/log/nginx/error.log
grep -c "connect() failed" /var/log/nginx/error.log

# 3. Воспроизводим гонку keepalive: отправляем POST, ждём дольше idle-таймаута
#    бэкенда, затем ещё POST. С исправлением оба должны вернуть 200.
for i in 1 2; do
  curl -s -o /dev/null -w "POST %{http_code}\n" -X POST https://app.example.com/api/
  sleep 20
done

# 4. Убеждаемся, что Nginx закрывает idle-соединения первым
ss -tnp | grep 3000 | head
```

После исправления: `prematurely closed` перестаёт расти, а повторные POST после простоя возвращают `200` вместо `502`.

## Чек-лист, если что-то всё ещё не работает

- [ ] **`prematurely closed` всё ещё появляется** — `keepalive_timeout` в Nginx всё ещё больше idle-таймаута бэкенда. Опустите Nginx до 15 с или поднимите бэкенд до 65 с.
- [ ] **Вместо этого `connect() failed (111: Connection refused)`** — бэкенд не слушает порт; это падение/перезапуск, а не гонка keepalive.
- [ ] **Падает только POST, GET работает** — GET повторяется по умолчанию, POST — нет. Проверьте `proxy_next_upstream` и убедитесь, что POST идемпотентен, если добавляете `non_idempotent`.
- [ ] **Node.js** — `server.keepAliveTimeout` не задан (по умолчанию 5 с), а `keepalive_timeout` в Nginx — 60 с.
- [ ] **Gunicorn** — `--keep-alive` всё ещё 2 с; поднимите до 65 с или уберите `keepalive` из этого upstream.
- [ ] **PHP-FPM** — `fastcgi_keep_conn` выключен, а upstream keepalive включён; уберите `keepalive` из PHP-upstream.
- [ ] **Go** — `http.Server.IdleTimeout` равен 0 (без лимита), но балансировщик перед ним закрывает idle-соединения раньше; выровняйте idle-таймаут балансировщика с Nginx.
- [ ] **502 коррелирует с деплоями/перезапусками** — процесс бэкенда убивают; проверьте OOM, `max_requests`-рециклинг и стратегию деплоя.