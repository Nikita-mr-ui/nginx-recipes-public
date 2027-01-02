---
slug: nginx-grafana-reverse-proxy
title: "Grafana Behind Nginx: Reverse Proxy with WebSocket (Grafana Live) and Correct Redirects"
problem: "Grafana loads behind Nginx, but login redirects to the wrong host or scheme, and Live features fail because WebSocket upgrades are not proxied."
tags: ["grafana", "reverse-proxy", "websocket", "monitoring"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## What's the Problem

Grafana builds redirects, asset URLs, and invite links from its configured external address. Behind a reverse proxy without matching `domain` and `root_url` in `grafana.ini`, it keeps redirecting to `http://localhost:3000` or drops to plain HTTP. Separately, Grafana Live streams updates over a WebSocket at `/api/live/ws`; without `Upgrade` and `Connection` headers Nginx answers `400`/`502` and live panels simply never update. Hosting Grafana under a subpath adds a third layer: `serve_from_sub_path` and trailing slashes in `proxy_pass`.

## Working Config (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream grafana {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    listen [::]:80;
    server_name grafana.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name grafana.example.com;

    ssl_certificate     /etc/letsencrypt/live/grafana.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/grafana.example.com/privkey.pem;

    # Dashboards JSON, snapshots, report uploads
    client_max_body_size 32m;

    location / {
        proxy_pass http://grafana;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # Grafana Live WebSocket (/api/live/ws)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

Matching settings in `grafana.ini` (without them, redirects point to the wrong URL):

```ini
[server]
domain = grafana.example.com
root_url = https://grafana.example.com/
```

When TLS terminates at Nginx, `root_url` must say `https://` explicitly — the default `%(protocol)s://%(domain)s:%(http_port)s/` template produces the wrong scheme and port.

## If Hosting Under a Subpath (`/grafana/`)

```nginx
location /grafana/ {
    proxy_pass http://127.0.0.1:3000;   # no trailing slash: Grafana expects the prefix itself
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

```ini
[server]
domain = example.com
root_url = https://example.com/grafana/
serve_from_sub_path = true
```

`serve_from_sub_path = true` makes Grafana itself serve under `/grafana/`, so `proxy_pass` must **not** strip the prefix. A trailing slash after `:3000/` would remove `/grafana/` and break every route.

## What to Customize

- **Port `3000`** — Grafana's default HTTP port. If Grafana runs in Docker and Nginx is also a container, replace `127.0.0.1` with the service name (`grafana:3000`).
- **`ssl_certificate` / `ssl_certificate_key`** — your certificate files (Let's Encrypt `fullchain.pem` / `privkey.pem` or your CA).
- **`domain` / `root_url`** — must match the external URL exactly: scheme, host, subpath, and port (if non-standard). This is the single most common cause of "login redirects to localhost".
- **TLS** — terminate HTTPS in Nginx, pass `X-Forwarded-Proto $scheme`, and set `root_url` to `https://...`.
- **Grafana Live** — enabled by default (`[live] enabled = true`); if it was disabled, Live panels won't update no matter what Nginx does.
- **`proxy_read_timeout 300s`** — keeps Live WebSocket sessions alive longer than the default 60s.
- **Keepalive to upstream** — the `map` sets `Connection: close` for non-WebSocket requests. If you use an `upstream` block with `keepalive`, put the `Upgrade`/`Connection` headers in a dedicated `location /api/live/` instead.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Login page: expect 200 or 302 to /login with the correct host in Location
curl -I -H "Host: grafana.example.com" https://grafana.example.com/

# 3. WebSocket upgrade for Grafana Live: expect 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: grafana.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://grafana.example.com/api/live/ws
```

## Checklist If Grafana Misbehaves Behind Nginx

- [ ] `502 Bad Gateway` — wrong port (`3000`), or Grafana binds only to `127.0.0.1` while Nginx runs in another container; use the container name or bind `0.0.0.0`.
- [ ] Redirect after login goes to `http://localhost:3000` or the wrong scheme — `root_url`/`domain` in `grafana.ini` not updated, or `X-Forwarded-Proto` missing.
- [ ] Live dashboards don't update and DevTools shows WebSocket `400`/`502` — `Upgrade`/`Connection` headers missing; the `map` must be in the `http` context, not inside `server`.
- [ ] Subpath: assets and links 404 — `serve_from_sub_path = true` missing, `root_url` lacks `/grafana/`, or `proxy_pass` has a trailing slash that strips the prefix.
- [ ] Login loop or cookies not saved — scheme mismatch (`root_url https` vs actual HTTP), or `[security] cookie_secure` is true while the browser sees HTTP.
- [ ] Large dashboards render slowly — enable gzip in the Grafana location (`gzip on;` with `application/json` in `gzip_types`); unlike SSE, buffering is fine here.
- [ ] Grafana Live disabled in config — set `[live] enabled = true` and restart Grafana.