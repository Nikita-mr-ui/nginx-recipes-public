---
slug: nginx-client-max-body-size-413
title: "Nginx 413 Request Entity Too Large: where to put client_max_body_size"
problem: "Uploads return 413 even after raising client_max_body_size because the directive is set in the wrong context, overridden in a nested location, or a proxy/app in front of Nginx has its own limit."
tags: ["413", "client_max_body_size", "uploads", "reverse-proxy"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-01"
---

## What's the Problem

`413 Request Entity Too Large` means Nginx (or something in front of it) rejected the request body before it reached your application. The directive that controls this in Nginx is `client_max_body_size`, which defaults to **1m**. Raising it often does not help for one of these reasons:

- **Wrong context** — set inside `location /`, but the request lands in a different `location` that has its own `client_max_body_size` (or inherits from `server`/`http`).
- **Nested override** — a regex location (`location ~ \.php`) or an exact location handles the upload and has a smaller inherited value.
- **Front proxy limit** — Cloudflare (100 MB on Free/Pro), a load balancer, or another Nginx in front returns 413 before your Nginx sees the request.
- **App-level limit** — Express `body-parser`/`multer`, Django `DATA_UPLOAD_MAX_MEMORY_SIZE`, PHP `upload_max_filesize`/`post_max_size`; the 413 comes from the app, not Nginx.
- **Chunked upload** — `Content-Length` is absent and the body exceeds the limit; Nginx still returns 413 once the cumulative size crosses the threshold.
- **`client_max_body_size 0`** disables the check entirely (not recommended for public endpoints).

## Working Config (Nginx 1.26 / 1.27+)

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    # Default limit for the whole site (inherited unless overridden)
    client_max_body_size 10m;
    client_body_timeout 60s;

    # Small JSON API — keep a tight limit
    location /api/ {
        client_max_body_size 1m;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Upload endpoint — raise the limit only here
    location /upload {
        client_max_body_size 2g;
        client_body_timeout 300s;

        # Stream the body to the backend instead of buffering it on disk
        proxy_request_buffering off;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }

    # Optional: custom 413 page
    # error_page 413 = @too_large;
    # location @too_large {
    #     return 413 "File too large\n";
    # }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

If Nginx is only a reverse proxy in front of another Nginx, set `client_max_body_size` in **both** layers; the smaller value wins:

```nginx
location / {
    proxy_pass http://backend;
    proxy_http_version 1.1;

    client_max_body_size 2g;
    proxy_request_buffering off;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## What to Customize

- **`client_max_body_size`** — set it at the narrowest context that needs it (`location /upload`) rather than globally. Suffixes `m`/`g` are supported; `0` disables the check.
- **`client_body_timeout`** — how long Nginx waits between reads of the request body; slow clients can hit it even below the size limit.
- **`proxy_request_buffering off`** — streams the body to the backend; useful for large uploads, but the backend must handle streaming input.
- **`client_body_temp_path`** — where Nginx stores buffered bodies; check free disk space if buffering stays enabled.
- **Front proxy / CDN** — Cloudflare's default limit is 100 MB on Free/Pro; raise it in the Cloudflare plan or upload in chunks. AWS ALB has its own limits.
- **Application limits** — Express `express.json({ limit: '2gb' })` / `multer({ limits: { fileSize: ... } })`; PHP `upload_max_filesize`, `post_max_size`; Django `DATA_UPLOAD_MAX_MEMORY_SIZE` and `FILE_UPLOAD_MAX_MEMORY_SIZE`.
- **`error_page 413`** — optional custom response; without it Nginx returns its built-in 413 page.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Confirm which server/location handles the request (effective config)
sudo nginx -T | grep -n "client_max_body_size"

# 3. Upload a file above the old limit and confirm 200 instead of 413
truncate -s 5M /tmp/test5m.bin
curl -i -F "file=@/tmp/test5m.bin" https://app.example.com/upload

# 4. Confirm 413 still works on the tight API location
curl -i -F "file=@/tmp/test5m.bin" https://app.example.com/api/upload

# 5. Check where the 413 comes from (Nginx vs app vs CDN)
curl -I -X POST -H "Content-Length: 200000000" https://app.example.com/upload
```

Step 5's response `Server` header tells you whether the 413 was produced by Nginx or an upstream proxy/app.

## Checklist If 413 Still Happens

- [ ] **`client_max_body_size` is set in the wrong block** — run `sudo nginx -T | grep -n client_max_body_size` and check which `server`/`location` actually handles the path.
- [ ] **Nested location overrides it** — regex or exact `location` (e.g. `location ~ \.php`) may carry a smaller inherited limit.
- [ ] **Front proxy/CDN limit** — Cloudflare 100 MB, LB, or another Nginx in front; check the response `Server` header and the proxy's logs.
- [ ] **App-level limit** — Express `body-parser`/`multer`, PHP `post_max_size`, Django limits; Nginx passes the request, app returns 413.
- [ ] **Chunked upload** — no `Content-Length`; Nginx rejects once the cumulative body crosses the limit.
- [ ] **`client_body_timeout` too low** — slow uploads fail even below the size limit (usually 408, but some clients report it as 413).
- [ ] **Disk full / `client_body_temp_path`** — when buffering is on, Nginx cannot write the temp file and rejects the request.
- [ ] **`client_max_body_size 0`** — disables the check for that context; avoid on public endpoints.
- [ ] **HTTP/2** — `client_max_body_size` works the same; if you see 413 only on HTTP/2, check the front proxy's HTTP/2 body limit.