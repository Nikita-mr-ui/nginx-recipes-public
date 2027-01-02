---
slug: nginx-home-assistant-reverse-proxy
title: "Home Assistant Behind Nginx: Fix 400 Bad Request with trusted_proxies and Proxy /api/websocket"
problem: "Home Assistant returns 400 Bad Request behind Nginx, or the UI loads but stays disconnected because the /api/websocket upgrade is not proxied."
tags: ["home-assistant", "reverse-proxy", "websocket", "trusted-proxies", "400"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## What's the Problem

Home Assistant rejects requests that arrive through a reverse proxy unless it is explicitly told to trust that proxy. The two distinct symptoms are:

- **`400: Bad Request`** — Home Assistant sees `X-Forwarded-For` from an address that is not listed in `trusted_proxies`. Every request through Nginx is refused before it reaches the UI.
- **UI loads but stays “Disconnected” / blank** — the HTTP part works, but the frontend opens a WebSocket to `/api/websocket`. Without `Upgrade` and `Connection` headers and HTTP/1.1, the handshake fails.

There is also a third trap: Home Assistant does **not** support being served under a subpath (`/ha/`). It must sit at the root of its own hostname.

## Working Config (Nginx 1.26 / 1.27+)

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

    # Backups, media, add-on uploads
    client_max_body_size 512m;

    # HSTS (uncomment once HTTPS works on all subdomains)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://homeassistant;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket upgrade for the frontend (also covers /api/websocket)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Real-time state stream is long-lived
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        proxy_buffering off;
    }

    # Explicit block for the HA WebSocket endpoint (optional but clearer)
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

## Tell Home Assistant to Trust the Proxy

Add this to `configuration.yaml` (indentation matters — it must be under `http:`):

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
    - ::1
    # If Nginx runs in Docker, add its container IP or subnet, e.g.:
    # - 172.30.33.0/24
```

Then **restart** Home Assistant (a simple YAML reload is not enough for HTTP settings).

To find the exact address to trust, check the Home Assistant log — it prints:

```text
A request from a reverse proxy was received from 172.30.33.2, but your HTTP integration is not set-up for reverse proxies
```

That address (or its subnet) belongs in `trusted_proxies`.

### Newer Home Assistant versions (2026.8+)

The same settings can be managed in the UI: **Settings → System → Network → HTTP server → Reverse proxy**. Enable “Trust X-Forwarded-For”, add the proxy address or subnet to trusted proxies, save and restart. The YAML keys remain valid and are the portable option.

## What to Customize

- **`server_name`** and **`ssl_certificate` / `ssl_certificate_key`** — your domain and certificate paths.
- **`upstream homeassistant`** — `127.0.0.1:8123` for a local HA, or the container/service name (`homeassistant:8123`) if Nginx runs in Docker on the same network.
- **`trusted_proxies`** — must contain the IP that Home Assistant sees as the TCP peer, i.e. Nginx's address. Using a subnet (`172.30.33.0/24`) is convenient when the proxy IP can change.
- **`proxy_read_timeout` / `proxy_send_timeout`** — HA's WebSocket can stay idle for long periods; the default 60s drops the stream and the UI shows “disconnected”. `86400s` is a common value.
- **`client_max_body_size`** — raise if you upload large backups or media; the default 1m is too small for many HA workflows.
- **No subpath** — do not put Home Assistant under `/ha/`; serve it at the root of its own hostname.
- **`X-Forwarded-Proto $scheme`** — required when TLS terminates at Nginx, otherwise HA generates `http://` links.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Direct request with a proxy-style header must NOT return 400
#    (a 200 or 302 means the proxy is trusted)
curl -I -H "Host: ha.example.com" -H "X-Forwarded-For: 203.0.113.10" https://ha.example.com/

# 3. WebSocket handshake for /api/websocket: expect 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: ha.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://ha.example.com/api/websocket

# 4. In a browser: open the UI, then DevTools → Network → WS filter.
#    The /api/websocket connection should stay open (status 101), and the UI
#    should show live state updates instead of "Disconnected".
```

## Checklist If It Still Fails

- [ ] **400 Bad Request on every page** — `use_x_forwarded_for: true` is missing, `trusted_proxies` does not include the proxy IP, or the YAML indentation is wrong (the keys must be under `http:`).
- [ ] **Still 400 after editing `configuration.yaml`** — Home Assistant was not restarted; HTTP settings require a full restart.
- [ ] **Wrong IP in `trusted_proxies`** — look for “A request from a reverse proxy was received from …” in the HA log and add that address or its subnet.
- [ ] **UI loads but shows “Disconnected”** — `Upgrade`/`Connection` headers are missing, `proxy_http_version` is not `1.1`, or the `/api/websocket` location is not proxied.
- [ ] **WebSocket drops after ~60 seconds** — default `proxy_read_timeout` is 60s; raise it (e.g. `86400s`) in the proxying location.
- [ ] **502 Bad Gateway** — Nginx cannot reach HA on `8123`; check the upstream address or Docker network.
- [ ] **Redirects or links point to `http://`** — `X-Forwarded-Proto $scheme` is missing, or HA's external URL is misconfigured.
- [ ] **Nothing works under `/ha/`** — Home Assistant does not support subpath hosting; give it its own hostname at the root.
- [ ] **`nginx -t` fails on `Connection`** — the `map $http_upgrade $connection_upgrade` block must be in the `http` context, not inside `server`.