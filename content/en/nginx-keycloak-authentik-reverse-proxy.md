---
slug: nginx-keycloak-authentik-reverse-proxy
title: "Keycloak and Authentik Behind Nginx: Identity Providers, WebSocket, and Proxy Headers"
problem: "Keycloak or Authentik works directly, but behind Nginx redirects point to the wrong host/scheme, WebSocket consoles or Outposts fail, or requests are rejected with 400 because forwarded headers are missing."
tags: ["keycloak", "authentik", "reverse-proxy", "websocket", "oidc", "sso"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## What's the Problem

Keycloak and Authentik are identity providers: they build redirect URLs, cookie domains, and WebSocket endpoints from the host and scheme they see. Behind Nginx, several things break at once:

- **Wrong redirect host or scheme** — without `X-Forwarded-Proto` and `X-Forwarded-Host`, Keycloak redirects to `http://localhost:8080` and Authentik generates mixed-content URLs.
- **WebSocket failures** — Keycloak’s admin console and Authentik’s Outpost communication use WebSocket. Without `Upgrade`/`Connection` and HTTP/1.1, the handshake fails.
- **400 Bad Request** — Authentik ignores `X-Forwarded-*` from untrusted proxies; Keycloak may reject requests when `proxy-headers` is not enabled.
- **502 with `upstream sent too big header`** — OIDC/JWT tokens and session cookies in `Set-Cookie`/`Location` often exceed Nginx’s default 4–8 KB proxy buffers.
- **Context path mismatch** — if Keycloak is served under `/auth`, the proxy must set `X-Forwarded-Prefix` or Keycloak must be started with `KC_HTTP_RELATIVE_PATH=/auth`.
- **Large request bodies** — admin exports, realm imports, and token requests can exceed the default 1 MB limit.

## Working Config for Keycloak (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream keycloak {
    server 127.0.0.1:8080;
}

server {
    listen 80;
    listen [::]:80;
    server_name auth.example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name auth.example.com;

    ssl_certificate     /etc/letsencrypt/live/auth.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.example.com/privkey.pem;

    # Realm imports, admin exports
    client_max_body_size 100m;

    # Large OIDC/JWT headers and session cookies
    proxy_buffer_size          16k;
    proxy_buffers              4 32k;
    proxy_busy_buffers_size    64k;

    location / {
        proxy_pass http://keycloak;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # Keycloak admin console WebSocket
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
    }
}
```

Start Keycloak with the correct proxy settings:

```bash
# Keycloak 26+ (recommended)
kc.sh start --hostname=https://auth.example.com --proxy-headers=xforwarded

# Older versions: KC_PROXY=edge and KC_HOSTNAME
```

If Keycloak is served under a context path (`/auth`), set `KC_HTTP_RELATIVE_PATH=/auth` and proxy without stripping the prefix:

```nginx
location /auth/ {
    proxy_pass http://127.0.0.1:8080;   # no trailing slash
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Prefix /auth;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

## Working Config for Authentik (Nginx 1.26 / 1.27+)

Authentik uses WebSocket for Outpost communication and requires the proxy to be trusted via `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream authentik {
    server 127.0.0.1:9443;
    keepalive 10;
}

server {
    listen 80;
    listen [::]:80;
    server_name sso.example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name sso.example.com;

    ssl_certificate     /etc/letsencrypt/live/sso.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sso.example.com/privkey.pem;

    # Static assets, flow background images, exports
    client_max_body_size 100m;

    # Large OIDC/JWT headers and session cookies
    proxy_buffer_size          16k;
    proxy_buffers              4 32k;
    proxy_busy_buffers_size    64k;

    location / {
        proxy_pass https://authentik;
        proxy_http_version 1.1;

        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $http_host;

        # Authentik Outpost WebSocket
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

If Authentik runs behind another proxy or in Docker, ensure the proxy address is in `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`:

```env
AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS=127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
```

If Authentik is served under a subpath (`AUTHENTIK_WEB__PATH=/authentik`), proxy without stripping the prefix and set `X-Forwarded-Prefix`:

```nginx
location /authentik/ {
    proxy_pass https://authentik;
    proxy_http_version 1.1;

    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Prefix /authentik;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

## What to Customize

- **`upstream` port** — Keycloak defaults to `8080` (or `8443` for HTTPS); Authentik defaults to `9443` for its HTTPS listener. If they run in Docker, replace `127.0.0.1` with the service name (`keycloak:8080`, `authentik:9443`).
- **`ssl_certificate` / `ssl_certificate_key`** — your certificate files.
- **`client_max_body_size`** — raise for realm imports, admin exports, and large token requests; 100m is a safe starting point.
- **`proxy_buffer_size` / `proxy_buffers` / `proxy_busy_buffers_size`** — set to `16k` / `4 32k` / `64k` so long OIDC/JWT headers and session cookies fit; defaults (4–8 KB) cause 502 with `upstream sent too big header`.
- **`Host` vs `$http_host`** — Authentik docs recommend `Host $http_host` to preserve non-standard ports. Keycloak typically works with `Host $host`, but include `X-Forwarded-Host $host` for correct redirects.
- **`X-Forwarded-Proto`** — mandatory when TLS terminates at Nginx; without it both IdPs generate `http://` URLs.
- **WebSocket** — both Keycloak (admin console) and Authentik (Outposts) need `proxy_http_version 1.1` plus `Upgrade`/`Connection` headers. The `map` block must be in the `http` context.
- **Keycloak proxy mode** — run with `--proxy-headers=xforwarded` (Keycloak 26+) so it trusts `X-Forwarded-*` from Nginx.
- **Authentik trusted proxies** — add the proxy’s source IP/subnet to `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`; otherwise forwarded headers are ignored and you get 400 or endless loading.
- **Context paths** — if Keycloak is under `/auth`, use `KC_HTTP_RELATIVE_PATH=/auth` and `X-Forwarded-Prefix /auth`; for Authentik use `AUTHENTIK_WEB__PATH=/authentik` and `X-Forwarded-Prefix /authentik`.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Keycloak: login page should use the public host and https in redirects
curl -I https://auth.example.com/realms/master/protocol/openid-connect/auth?client_id=admin-cli
# Location header must start with https://auth.example.com/

# 3. Keycloak WebSocket: admin console connection
curl -i -N --max-time 5 \
  -H "Host: auth.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://auth.example.com/realms/master/protocol/openid-connect/logout

# 4. Authentik: login page and static assets load over https
curl -I https://sso.example.com/
curl -I https://sso.example.com/static/dist/assets/images/flow_background.jpg

# 5. Authentik WebSocket: Outpost connection
curl -i -N --max-time 5 \
  -H "Host: sso.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://sso.example.com/ws/client/

# 6. Check Authentik logs for "no upgrade available" or missing Host errors
docker compose logs server | tail -n 50
```

## Checklist If Something Still Fails

- [ ] **Keycloak redirects to `http://localhost:8080`** — start Keycloak with `--proxy-headers=xforwarded` (or `KC_PROXY=edge`) and ensure `X-Forwarded-Proto $scheme` / `X-Forwarded-Host $host` are set.
- [ ] **Keycloak admin console WebSocket fails** — `proxy_http_version 1.1` and `Upgrade`/`Connection` headers are missing, or the `map` is inside `server`.
- [ ] **Keycloak under `/auth` returns 404** — `KC_HTTP_RELATIVE_PATH=/auth` is not set, or `X-Forwarded-Prefix /auth` is missing.
- [ ] **Authentik returns 400 or shows endless loading** — the proxy IP is not in `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`, so forwarded headers are ignored.
- [ ] **Authentik Outposts disconnect / “no upgrade available”** — WebSocket headers are missing, or `proxy_http_version` is not 1.1.
- [ ] **Authentik redirects to `https://authentik` instead of the public host** — `Host $http_host` is missing or overwritten; keep `proxy_set_header Host $http_host;`.
- [ ] **Authentik under a subpath returns 404 on assets** — `AUTHENTIK_WEB__PATH` and `X-Forwarded-Prefix` are not set consistently, or `proxy_pass` has a trailing slash stripping the prefix.
- [ ] **413 on realm import / token request** — `client_max_body_size` is still at 1m; raise it in the IdP location.
- [ ] **502 with `upstream sent too big header while reading response header from upstream`** — OIDC/JWT tokens and session cookies exceed default proxy buffers; add `proxy_buffer_size 16k; proxy_buffers 4 32k; proxy_busy_buffers_size 64k;` in the server block.
- [ ] **502 Bad Gateway** — wrong upstream port or the IdP is not reachable from the proxy (Docker service name vs `127.0.0.1`).