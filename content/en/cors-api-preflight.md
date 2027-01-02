---
slug: cors-api-preflight
title: "Nginx CORS Headers: Proper OPTIONS Preflight Without Duplicate Headers"
problem: "Browser blocks API requests with CORS errors, or Nginx and the backend both send Access-Control-Allow-Origin causing a duplicate header failure."
tags: ["cors", "api", "headers", "options"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

Browsers send an `OPTIONS` preflight request before cross-origin `POST`, `PUT`, `DELETE`, or `Authorization`-bearing requests. Common mistakes include forgetting the `always` flag on `add_header` (which drops CORS headers on `4xx`/`5xx` responses, hiding the real error behind a CORS failure) or adding headers in Nginx while the backend also sets them—causing browsers to reject `Access-Control-Allow-Origin: *, *`.

## Working Config

```nginx
map $http_origin $cors_origin {
    default "";
    "https://example.com"           $http_origin;
    "https://www.example.com"       $http_origin;
    "~^http://localhost(:[0-9]+)?$" $http_origin;
}

server {
    listen 80;
    server_name example.com;

    location /api/ {
        # Handle preflight OPTIONS directly in Nginx
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' $cors_origin always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, PATCH, DELETE, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, X-Requested-With' always;
            add_header 'Access-Control-Allow-Credentials' 'true' always;
            add_header 'Access-Control-Max-Age' 86400 always;
            return 204;
        }

        # Strip backend CORS headers to prevent duplicate values
        proxy_hide_header 'Access-Control-Allow-Origin';
        proxy_hide_header 'Access-Control-Allow-Credentials';

        add_header 'Access-Control-Allow-Origin' $cors_origin always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

## What to Customize

- `map $http_origin $cors_origin` — whitelist your frontend domains instead of using `*`, which browsers forbid when `Access-Control-Allow-Credentials: true` is used.
- `always` — mandatory on every `add_header` directive so CORS headers are still attached on `400`, `401`, `429`, and `500` responses.
- `proxy_hide_header` — prevents duplicate headers if Express (`cors()`), FastAPI, or Django also emits CORS headers.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Test OPTIONS preflight (expect 204 No Content and Access-Control-Allow-Origin)
curl -i -X OPTIONS \
  -H "Host: example.com" \
  -H "Origin: https://example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: Authorization, Content-Type" \
  http://127.0.0.1/api/
  # 3. Test an actual GET request and verify Access-Control-Allow-Origin appears only once (no backend duplicates)
curl -sI -H "Host: example.com" -H "Origin: https://example.com" http://127.0.0.1/api/ 
```

## Checklist If CORS Still Fails

- [ ] Browser shows CORS error only when backend returns `401` or `500` — `always` parameter is missing on `add_header`.
- [ ] Error says `multiple values '..., ...'` — backend is also setting CORS headers; add `proxy_hide_header`.
- [ ] `Access-Control-Allow-Origin` is `*` alongside `Access-Control-Allow-Credentials: true` — browsers block wildcard origins with cookies/auth; use the `map` block above.
- [ ] `map` block is placed inside `server` instead of `http` — `map` is only valid in the `http` context.