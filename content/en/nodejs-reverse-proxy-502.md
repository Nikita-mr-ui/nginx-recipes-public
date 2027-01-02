---
slug: nodejs-reverse-proxy-502
title: "Nginx + Node.js/Express: Reverse Proxy and Causes of 502 Bad Gateway"
problem: "The Express app works locally, but returns 502 Bad Gateway or connection refused behind Nginx."
tags: ["nodejs", "express", "reverse-proxy", "502"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

A 502 means Nginx could not get a valid response from the upstream server. For Node.js, this almost always happens because the app is listening on `127.0.0.1` instead of `0.0.0.0` (inside a container), the port is wrong, `localhost` resolves to IPv6 `::1` while Node listens only on IPv4, or the process simply crashed.

## Working Config

```nginx
upstream node_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
    }
}
```

## If Node.js Runs in Docker

Use the service name and make sure Express listens on `0.0.0.0`:

```js
app.listen(3000, '0.0.0.0');
```

```nginx
upstream node_app {
    server api:3000;
    keepalive 32;
}
```

## What to Customize

- `3000` — the internal Node.js port.
- `keepalive 32` — connection reuse to the backend.
- In Docker, do not use `127.0.0.1`: inside the Nginx container, that refers to Nginx itself rather than another container.

## Verify It Works

```bash
# 1. Validate config syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Confirm backend responds directly, then verify Nginx proxies it with 200 OK
curl -I http://127.0.0.1:3000 && curl -I -H "Host: example.com" http://127.0.0.1/
```

## Checklist If You Still Get 502

- [ ] Verify Node is listening on the right interface: `ss -tlnp | grep 3000` or `netstat`.
- [ ] Run `curl -I http://127.0.0.1:3000` from the same machine/container.
- [ ] Check Nginx logs: `connect() failed (111: Connection refused)` means the backend isn't listening; `upstream prematurely closed` means the app is crashing.
- [ ] Do not use `localhost` in `proxy_pass` if Node only listens on IPv4—use `127.0.0.1`.