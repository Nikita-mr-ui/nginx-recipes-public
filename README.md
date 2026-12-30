# Nginx Recipes

> Production-ready, copy-paste **Nginx 1.26–1.27+** configurations for real-world problems. Tested with `nginx -t` and `curl`. No fluff, no outdated 2015 workarounds.

🌐 **Live Catalog:** [nginx.langx.space/en/](https://nginx.langx.space/en/) | [Русская версия](https://nginx.langx.space/ru/)  


---

## Why Nginx Recipes?

Most search results for Nginx issues still point to decade-old blog posts with deprecated directives (`listen 443 ssl http2;`), missing `always` flags on CORS headers, or workarounds no longer needed in modern Nginx OSS.

Every recipe in the catalog includes:
- **Working Config** validated with `nginx -t` on **Nginx 1.26 / 1.27+**
- **Modern Alternatives** (such as native `server app:8080 resolve;` in Nginx 1.27.3+ OSS)
- **Verify It Works** — real `curl` and `openssl` commands with expected HTTP status codes (`101`, `204`, `301`, `429`)
- **Debugging Checklists** for edge cases

---

## Recipes Catalog

### Reverse Proxy & Containers
- **[Nginx + Docker Dynamic Upstream](https://nginx.langx.space/en/docker-dynamic-upstream/)** — Prevent `502 Bad Gateway` after container restarts using `resolver` variables or Nginx 1.27.3+ `resolve`.
- **[Nginx + Node.js / Express Reverse Proxy](https://nginx.langx.space/en/nodejs-reverse-proxy-502/)** — Fix `502` and `Connection refused` (`0.0.0.0` binding, IPv4 vs `localhost` `::1`, `keepalive`).
- **[Grafana Behind Nginx](https://nginx.langx.space/en/nginx-grafana-reverse-proxy/)** — Reverse proxy with WebSocket (`Grafana Live`), `root_url` redirects, and `/grafana/` subpath support.
- **[Portainer Behind Nginx](https://nginx.langx.space/en/nginx-portainer-reverse-proxy/)** — Proxy ports `9000` (HTTP) and `9443` (HTTPS), WebSocket container console, and large stack uploads.
- **[Nginx + SSE (Server-Sent Events)](https://nginx.langx.space/en/sse-server-sent-events-proxy/)** — Stream AI/LLM responses and live events without buffering (`proxy_buffering off`, `X-Accel-Buffering: no`).
- **[WebSocket & Socket.io Proxy](https://nginx.langx.space/en/websocket-socketio-proxy/)** — Proper `Upgrade` / `Connection` mapping without silent `proxy_set_header` resets or 60s disconnects.

### Timeouts, Caching & Performance
- **[proxy_read_timeout & Hidden Retries](https://nginx.langx.space/en/proxy-read-timeout-retries/)** — Why `504` waits `2x` longer and duplicates slow `GET` requests across upstreams (`proxy_next_upstream`).
- **[Gzip & Brotli Compression + Static Caching](https://nginx.langx.space/en/gzip-brotli-static-cache/)** — Compress JSON/JS/CSS and configure immutable cache headers for fingerprinted assets.
- **[React / Vue / Angular SPA History Fallback](https://nginx.langx.space/en/spa-history-fallback/)** — Fix `404` on page refresh (`/dashboard`) with `try_files` and proper cache headers.

### Security, SSL & Traffic Control
- **[Nginx Certbot SSL/HTTPS & Auto-Renewal](https://nginx.langx.space/en/nginx-certbot-ssl-https-setup-renewal/)** — `fullchain.pem`, `http2 on;`, ACME challenge routing, and `deploy_hook` reloads.
- **[Nginx Behind Cloudflare (Real Client IP)](https://nginx.langx.space/en/real-ip-cloudflare-proxy/)** — Restore real visitor IPs with `set_real_ip_from` and `CF-Connecting-IP` so `limit_req` works properly.
- **[API Rate Limiting (`limit_req`)](https://nginx.langx.space/en/rate-limiting-api/)** — Protect APIs and login endpoints using `burst`, `nodelay`, and `429 Too Many Requests`.
- **[CORS & OPTIONS Preflight](https://nginx.langx.space/en/cors-api-preflight/)** — Clean `204` preflight handling with `always` and `proxy_hide_header` to avoid duplicate headers.
- **[Basic HTTP Authentication (`auth_basic`)](https://nginx.langx.space/en/basic-auth-protect-location/)** — Password-protect admin areas with `bcrypt` (`htpasswd -B`) while keeping `/healthz` open.
- **[Nginx Security Hardening](https://nginx.langx.space/en/security-hardening-hide-headers/)** — Hide `Server` version, block `.env` / `.git` leaks, and drop malicious bots with `444`.

---

## Request a Recipe / Report an Issue

Found an edge case, outdated directive, or want to request a specific Nginx configuration?
- 👉 **[Open an Issue](../../issues/new)** with your use case or `error.log` snippet — tested configs are added regularly.

---

## License

MIT © 2026 [Rubin](https://nginx.langx.space/en/)
