# Nginx Recipes

[![Nginx](https://shields.io)](https://nginx.langx.space/en/)
[![Recipes](https://shields.io)](https://nginx.langx.space/en/)
[![Languages](https://shields.io)](https://nginx.langx.space/ru/)
[![License: MIT](https://shields.io)](LICENSE)

> Production-ready, copy-paste **Nginx 1.26–1.27+** configurations for real-world problems. Tested with `nginx -t` and `curl`. No fluff, no outdated 2015 workarounds.

🌐 **Live Catalog:** [nginx.langx.space/en/](https://nginx.langx.space/en/) · [Русская версия (nginx.langx.space/ru/)](https://nginx.langx.space/ru/)

---

## Why Nginx Recipes?

Most search results for Nginx issues still point to decade-old blog posts with deprecated directives (`listen 443 ssl http2;`), missing `always` flags on CORS headers, or workarounds no longer needed in modern Nginx OSS.

Every recipe in this repository includes:
- **Working Config** validated with `nginx -t` on **Nginx 1.26 / 1.27+**
- **Modern Directives** (`http2 on;`, `proxy_cache_use_stale`, dynamic `resolver`, proper `map` contexts)
- **Verify It Works** — real `curl` and `openssl` commands with expected HTTP status codes (`101`, `204`, `301`, `429`)
- **Debugging Checklists** covering common production pitfalls

---

## Recipes Catalog (25)

### Reverse Proxy, Apps & Containers
- **[Nginx + Docker Dynamic Upstream](https://nginx.langx.space/en/docker-dynamic-upstream/)** ([RU](https://langx.space)) — Prevent `502 Bad Gateway` after container restarts using `resolver` variables.
- **[Nginx + Node.js / Express Reverse Proxy](https://nginx.langx.space/en/nodejs-reverse-proxy-502/)** ([RU](https://langx.space)) — Fix `502` and `Connection refused` (`0.0.0.0` binding, IPv4 vs `localhost` `::1`, `keepalive`).
- **[Keycloak and Authentik Behind Nginx](https://langx.space)** ([RU](https://langx.space)) — Forwarded headers, WebSocket consoles/Outposts, and `proxy_buffer_size` fixes for large OIDC/JWT headers.
- **[Grafana Behind Nginx](https://nginx.langx.space/en/nginx-grafana-reverse-proxy/)** ([RU](https://langx.space)) — Reverse proxy with WebSocket (`Grafana Live`), `root_url` redirects, and `/grafana/` subpath support.
- **[Home Assistant Behind Nginx](https://langx.space)** ([RU](https://langx.space)) — Fix `400 Bad Request` with `trusted_proxies` and proxy `/api/websocket`.
- **[n8n Behind Nginx](https://langx.space)** ([RU](https://langx.space)) — WebSocket editor (`Connection lost` fix), long-running workflows (`3600s`), and large payloads.
- **[Nextcloud Behind Nginx](https://langx.space)** ([RU](https://langx.space)) — WebDAV, 10 GB uploads without 0-byte files, and `.well-known` CalDAV/CardDAV redirects.
- **[Portainer Behind Nginx](https://nginx.langx.space/en/nginx-portainer-reverse-proxy/)** ([RU](https://langx.space)) — Proxy ports `9000` (HTTP) and `9443` (HTTPS), WebSocket container console, and large stack uploads.
- **[Nginx + SSE (Server-Sent Events)](https://nginx.langx.space/en/sse-server-sent-events-proxy/)** ([RU](https://langx.space)) — Stream AI/LLM responses and live events without buffering (`proxy_buffering off`, `gzip off`).
- **[WebSocket & Socket.io Proxy](https://nginx.langx.space/en/websocket-socketio-proxy/)** ([RU](https://langx.space)) — Proper `Upgrade` / `Connection` mapping without `400`/`502` or 60s disconnects.

### PHP, WordPress & Frameworks
- **[WordPress Behind Nginx (`fastcgi_cache`)](https://langx.space)** ([RU](https://langx.space)) — Full-page FastCGI caching with `/wp-admin/`, WooCommerce, and logged-in cookie bypass.
- **[Nginx + PHP-FPM for Laravel and Symfony](https://langx.space)** ([RU](https://langx.space)) — Secure front controller (`$realpath_root`), arbitrary `.php` blocking, and `502` socket fixes.

### Caching, Timeouts & Performance
- **[Nginx Proxy Cache (`proxy_cache` + `use_stale`)](https://langx.space)** ([RU](https://langx.space)) — Cache API responses and static assets, serve stale data during outages, and prevent cache stampede.
- **[Nginx 502: Upstream Prematurely Closed Connection](https://langx.space)** ([RU](https://langx.space)) — Fix keepalive timeout races between Nginx and Node.js, Gunicorn, Go, or PHP-FPM.
- **[`proxy_read_timeout` & Hidden Retries](https://nginx.langx.space/en/proxy-read-timeout-retries/)** ([RU](https://langx.space)) — Why `504` waits `2x` longer and duplicates slow `GET` requests across upstreams (`proxy_next_upstream`).
- **[Gzip & Brotli Compression + Static Caching](https://nginx.langx.space/en/gzip-brotli-static-cache/)** ([RU](https://langx.space)) — Compress JSON/JS/CSS and configure `immutable` cache headers for fingerprinted assets.
- **[React / Vue / Angular SPA History Fallback](https://nginx.langx.space/en/spa-history-fallback/)** ([RU](https://langx.space)) — Fix `404` on page refresh (`/dashboard`) with `try_files` and `no-store` for `index.html`.

### SSL, Redirects, Security & Traffic Control
- **[Nginx Certbot SSL/HTTPS & Auto-Renewal](https://nginx.langx.space/en/nginx-certbot-ssl-https-setup-renewal/)** ([RU](https://langx.space)) — `fullchain.pem`, `http2 on;`, ACME challenge routing, and renewal hooks.
- **[Nginx 301 Redirects (`www`, HTTPS, Trailing Slash)](https://langx.space)** ([RU](https://langx.space)) — Single-hop canonicalization (`www` → apex, HTTP → HTTPS) and trailing slashes without loops.
- **[Nginx `413 Request Entity Too Large`](https://langx.space)** ([RU](https://langx.space)) — Where to place `client_max_body_size` across `http`/`server`/`location` and reverse proxy layers.
- **[Nginx Behind Cloudflare (Real Client IP)](https://nginx.langx.space/en/real-ip-cloudflare-proxy/)** ([RU](https://langx.space)) — Restore real visitor IPs with `set_real_ip_from` and `CF-Connecting-IP` so `limit_req` works properly.
- **[API Rate Limiting (`limit_req`)](https://nginx.langx.space/en/rate-limiting-api/)** ([RU](https://langx.space)) — Protect APIs and login endpoints using `burst`, `nodelay`, and `429 Too Many Requests`.
- **[CORS & OPTIONS Preflight](https://nginx.langx.space/en/cors-api-preflight/)** ([RU](https://langx.space)) — Clean `204` preflight handling with `always` and `proxy_hide_header` to avoid duplicate headers.
- **[Basic HTTP Authentication (`auth_basic`)](https://nginx.langx.space/en/basic-auth-protect-location/)** ([RU](https://langx.space)) — Password-protect admin areas with `.htpasswd` while keeping `/healthz` open.
- **[Nginx Security Hardening](https://nginx.langx.space/en/security-hardening-hide-headers/)** ([RU](https://langx.space)) — Hide `Server` version, block `.env` / `.git` / backup leaks, and drop malicious bots with `444`.

---

## Repository Structure

```text
content/
├── en/   # 25 English Nginx recipes (Markdown)
└── ru/   # 25 Russian Nginx recipes (Markdown)
```

---

## Request a Recipe / Report an Issue

Found an edge case, outdated directive, or want to request a specific Nginx configuration?
- 👉 **[Open an Issue](../../issues/new)** with your use case or `error.log` snippet — tested configs are added regularly.

---

## License

MIT © 2026 [Rubin](https://nginx.langx.space/en/)
