---
slug: spa-history-fallback
title: "React/Vue/Angular SPA Behind Nginx: History Fallback and Static Caching"
problem: "Refreshing the page on /dashboard returns 404 from Nginx because no dashboard file exists on disk."
tags: ["spa", "react", "try_files", "static"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## What's the Problem

An SPA uses `history.pushState` and a client-side router. When refreshing the page or navigating directly to `/dashboard`, the browser requests that path from Nginx, but there is no physical `dashboard` file on disk. Nginx needs to serve `index.html` so the app can resolve the route itself, while serving hashed static assets from `/assets/` directly with long-term caching.

## Working Config

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/app/dist;
    index index.html;

    # Hashed static assets — cache long-term
    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
        try_files $uri =404;
    }

    # Do not cache index.html so new releases are picked up immediately
    location = /index.html {
        add_header Cache-Control "no-store";
    }

    # SPA fallback: route everything that isn't a file to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## If the API Is on the Same Domain

If a Node.js/Express backend serves `/api`, define it before the SPA fallback:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## What to Customize

- `root` — path to your built `dist` (Vite, Webpack) or `build` (CRA/Next static export) directory.
- If static assets live in `/static/` or `/build/`, update `location /assets/`.
- Do not put `try_files ... /index.html` inside `location /api/`, or non-existent API endpoints will return HTML instead of `404`.
- For WebSocket/SSE on the same domain, add a dedicated `location` with `Upgrade`/`Connection` headers before `location /`.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Deep client route must return 200 OK (serving index.html) instead of 404
curl -I -H "Host: example.com" http://127.0.0.1/dashboard

# 3. Verify hashed assets get long-term immutable cache headers
curl -I -H "Host: example.com" http://127.0.0.1/assets/app.a1b2c3.js
```


## Checklist If You Still Get 404 or a Blank Page

- [ ] `/api/*` is defined before `location /`, otherwise requests fall through to `index.html`.
- [ ] The last argument in `try_files` is `/index.html`—this performs an internal redirect, not an external one.
- [ ] Verify that `/assets/...` actually exists on disk; otherwise the browser gets a `404` instead of `index.html`.
- [ ] If the app is hosted under a subpath (`/app/`), use `alias` carefully, set `base` in your bundler config, and configure `location /app/ { try_files $uri $uri/ /app/index.html; }` in Nginx.
- [ ] The fallback must be served with `Content-Type: text/html`—with `try_files`, Nginx automatically sets the MIME type based on the `.html` extension.