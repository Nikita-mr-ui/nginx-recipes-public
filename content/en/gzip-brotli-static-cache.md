---
slug: gzip-brotli-static-cache
title: "Nginx Gzip & Brotli Compression and Static Asset Caching"
problem: "JS bundles, CSS, and JSON API responses transfer uncompressed, slowing down page load and hurting Core Web Vitals."
tags: ["gzip", "brotli", "cache", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

By default, Nginx enables `gzip on` only for `text/html` and leaves JSON API responses, JavaScript, CSS, and SVG files uncompressed. Additionally, without explicit `Cache-Control` and `Vary: Accept-Encoding` headers, browsers either re-download static assets on every visit or proxies serve compressed payloads to incompatible clients.

## Working Config

```nginx
http {
    # Gzip compression (built into standard Nginx)
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 5;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        application/rss+xml
        image/svg+xml;

    server {
        listen 80;
        server_name example.com;
        root /var/www/app/dist;

        # Immutable cache for fingerprinted assets (e.g., app.a1b2c3.js)
        location ~* \.(?:js|css|woff2|svg|png|jpg|jpeg|webp|avif)$ {
            add_header Cache-Control "public, max-age=31536000, immutable";
            access_log off;
            try_files $uri =404;
        }

        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
        }
    }
}
```

## Optional: Brotli Compression (If `ngx_brotli` Module Is Installed)

Official Nginx packages don't bundle Brotli by default, but if you installed `libnginx-mod-brotli` (Debian/Ubuntu) or compiled `ngx_brotli`, add this alongside `gzip`:

```nginx
brotli on;
brotli_comp_level 5;
brotli_static on;
brotli_types text/plain text/css text/xml text/javascript application/javascript application/json image/svg+xml;
```

## What to Customize

- `gzip_comp_level 5` — sweet spot between CPU load and compression ratio (levels 6–9 cost noticeably more CPU for minimal size gain).
- `gzip_min_length 1024` — skips compressing tiny responses under 1 KB where header overhead outweighs savings.
- Do not include `image/png`, `image/jpeg`, or `font/woff2` in `gzip_types` — they are already compressed.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Request a JSON or JS endpoint with Accept-Encoding: gzip (expect Content-Encoding: gzip)
curl -I -H "Host: example.com" -H "Accept-Encoding: gzip" http://127.0.0.1/assets/app.a1b2c3.js
```

## Checklist If Compression Doesn't Trigger

- [ ] `Content-Encoding: gzip` is missing — verify the response `Content-Type` is listed in `gzip_types` and size exceeds `gzip_min_length` (1024 bytes).
- [ ] Antivirus or corporate proxy strips `Accept-Encoding` headers during local testing.
- [ ] `nginx -t` fails on `brotli on` — the `ngx_brotli` dynamic module is not installed or not loaded via `load_module modules/ngx_http_brotli_filter_module.so;` at the top of `nginx.conf`.
- [ ] `add_header` inside a `location` block wiped out parent headers — remember Nginx `add_header` inheritance rules.