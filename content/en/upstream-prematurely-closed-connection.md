---
slug: upstream-prematurely-closed-connection
title: "Nginx 502: upstream prematurely closed connection while reading response header"
problem: "Nginx returns intermittent 502 Bad Gateway with 'upstream prematurely closed connection' because it reuses a keepalive connection the backend has already closed."
tags: ["502", "upstream", "keepalive", "nodejs", "gunicorn", "php-fpm", "go"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## What's the Problem

The error line in `error.log` is:

```text
upstream prematurely closed connection while reading response header from upstream
```

Nginx established a TCP connection to the backend, sent the request, and the backend closed the socket **before sending a complete response header**. Two very different situations produce this:

1. **The backend actually crashed or was killed** — OOM, unhandled exception, worker timeout, rolling restart.
2. **A keepalive race** — Nginx keeps idle upstream connections in a pool longer than the backend does. When a request is sent on a connection the backend has *already* decided to close, the socket is reset. This is the most common cause of *intermittent* 502s that disappear after a retry.

The second case is specific to each stack because their idle timeouts differ:

- **Node.js** default `server.keepAliveTimeout` is **5 seconds**.
- **Gunicorn** default `--keep-alive` is **2 seconds**.
- **PHP-FPM** with `fastcgi_keep_conn off` closes the connection after every response.
- **Go** `http.Server.IdleTimeout` is **0 (unlimited)** by default, but an upstream load balancer often closes earlier.

If Nginx's `keepalive_timeout` is longer than the backend's idle timeout, the race is guaranteed under low traffic. The fix is to make **Nginx always the side that closes idle connections**, or to disable keepalive to that upstream.

## Working Config (Nginx 1.26 / 1.27+)

```nginx
upstream app_backend {
    server 127.0.0.1:3000;
    keepalive 32;
    keepalive_timeout 15s;     # Nginx closes idle connections after 15s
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

        # Required for upstream keepalive: clear Connection
        proxy_set_header Connection "";

        # Retry on a fresh connection when the pooled one was closed
        proxy_next_upstream error timeout http_502;
        proxy_next_upstream_tries 2;

        # Useful for diagnosing keepalive races
        proxy_socket_keepalive on;
    }
}
```

### Make the backend idle timeout longer than Nginx's

The rule of thumb: **backend idle timeout > Nginx `keepalive_timeout`**.

**Node.js / Express**

```js
const server = app.listen(3000);
server.keepAliveTimeout = 65000;   // 65s, longer than Nginx's 15s
server.headersTimeout = 66000;     // must be > keepAliveTimeout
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

If your FPM pool does not support persistent connections reliably, do **not** enable upstream keepalive for that upstream — just omit the `keepalive` directive from the PHP `upstream` block (or remove the upstream entirely):

```nginx
upstream php_backend {
    server unix:/run/php/php8.2-fpm.sock;
    # no keepalive directive: one connection per request, no race
}
```

## What to Customize

- **`keepalive_timeout 15s`** — keep it **shorter** than the backend's idle timeout. 10–15s is a safe default for Node/Gunicorn/Go.
- **`keepalive 32`** — number of idle connections cached per worker; tune to concurrency, not a fix for the race itself.
- **`proxy_next_upstream error timeout http_502`** — retries a request that hit a stale connection. `POST` is not retried by default; add `non_idempotent` only if your API is safe to retry.
- **`proxy_socket_keepalive on`** — enables TCP keepalive probes on the upstream socket, helping detect dead peers.
- **Backend settings** — `server.keepAliveTimeout` (Node), `--keep-alive` (Gunicorn), `IdleTimeout` (Go) must all be **greater** than Nginx's `keepalive_timeout`.
- **PHP-FPM** — if `fastcgi_keep_conn` is off, do not add `keepalive` to the PHP upstream to avoid the race entirely.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Count the two kinds of 502 in error.log
grep -c "prematurely closed" /var/log/nginx/error.log
grep -c "connect() failed" /var/log/nginx/error.log

# 3. Reproduce a keepalive race: send a POST, wait longer than the backend idle
#    timeout, then send another POST. With the fix, both must return 200.
for i in 1 2; do
  curl -s -o /dev/null -w "POST %{http_code}\n" -X POST https://app.example.com/api/
  sleep 20
done

# 4. Confirm Nginx closes idle connections first
ss -tnp | grep 3000 | head
```

Expected after the fix: `prematurely closed` stops growing, and repeated POSTs after idle periods return `200` instead of `502`.

## Checklist If Something Still Fails

- [ ] **`prematurely closed` still appears** — Nginx `keepalive_timeout` is still longer than the backend idle timeout. Lower Nginx to 15s or raise the backend to 65s.
- [ ] **`connect() failed (111: Connection refused)` instead** — the backend is not listening; this is a crash/restart issue, not a keepalive race.
- [ ] **Only POST fails, GET works** — GET is retried by default, POST is not. Check `proxy_next_upstream` and make sure the POST is idempotent if you add `non_idempotent`.
- [ ] **Node.js** — `server.keepAliveTimeout` is not set (default 5s) and Nginx `keepalive_timeout` is 60s.
- [ ] **Gunicorn** — `--keep-alive` is still 2s; raise it to 65s or remove `keepalive` from that upstream.
- [ ] **PHP-FPM** — `fastcgi_keep_conn` is off while upstream keepalive is on; remove `keepalive` from the PHP upstream.
- [ ] **Go** — `http.Server.IdleTimeout` is 0 (unlimited) but a load balancer in front closes idle connections earlier; align the LB idle timeout with Nginx.
- [ ] **502 correlates with deploys/restarts** — the backend process is being killed; check OOM, `max_requests` recycling, and deployment strategy.