---
slug: websocket-socketio-proxy
title: "WebSocket and Socket.io Behind Nginx: Proxying Without Drops"
problem: "Socket.io connects, but the connection constantly reconnects or fails with 400/502 through Nginx."
tags: ["websocket", "socketio", "proxy"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## What's the Problem

By default, Nginx proxies requests as HTTP/1.0 and does not forward the `Upgrade` and `Connection` headers. Socket.io first establishes a connection via HTTP long-polling and then attempts to upgrade to WebSocket. Without the proper headers, the upgrade fails, causing the client to either reconnect endlessly or receive `400`/`502` errors.

## Working Config

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream ws_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location /socket.io/ {
        proxy_pass http://ws_app;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location / {
        proxy_pass http://ws_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Connection "";
    }
}
```

## If Using Raw WebSocket Without Socket.io

Specify your path (for example, `/ws`) and keep the same headers:

```nginx
location /ws {
    proxy_pass http://ws_app;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;
}
```

## What to Customize

- `/socket.io/` — the default Socket.io path. If a custom `path` is configured on the client, update `location` to match it.
- `proxy_read_timeout 3600s` — prevents idle WebSocket connections from being dropped by the default 60-second timeout.
- In Docker, replace `127.0.0.1:3000` with the service name and container port (`api:3000`).
- For Socket.io, it is best to keep the polling fallback: do not force `transports: ['websocket']` on the client unless necessary.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Send a real WebSocket Upgrade handshake (must return HTTP/1.1 101 Switching Protocols)
curl -i -N \
  -H "Host: example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://127.0.0.1/socket.io/
```


## Checklist If It Still Doesn't Work

- [ ] In DevTools → Network, the connection status should be `101 Switching Protocols`, not `200`.
- [ ] The `map` block must be placed in the `http` context, not inside `server`.
- [ ] A `400` error usually indicates a missing `Upgrade` header or an invalid `Host`.
- [ ] If there is a CDN (such as Cloudflare) in front of Nginx, make sure WebSockets are enabled.
- [ ] Verify that your backend is listening on all interfaces (`0.0.0.0`) or the correct IP, rather than just `localhost` in case of an IPv6/IPv4 mismatch.