---
slug: nginx-nextcloud-reverse-proxy
title: "Nextcloud Behind Nginx: WebDAV, Large File Uploads, and CalDAV/CardDAV Redirects"
problem: "Nextcloud works through Nginx until a large upload stalls with 413/504, a WebDAV client gets zero-byte files, or CalDAV/CardDAV auto-discovery fails because the redirects are missing."
tags: ["nextcloud", "webdav", "reverse-proxy", "caldav", "carddav", "uploads"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## What's the Problem

Nextcloud is not a plain PHP app: it relies on WebDAV, chunked uploads, and well-known service discovery URLs. Behind Nginx, four things break most often:

- **WebDAV and `.well-known` paths** — Nextcloud expects `/remote.php/dav/`, `/remote.php/webdav/`, and redirects from `/.well-known/caldav` and `/.well-known/carddav`. Without them, clients (DAVx⁵, macOS, Thunderbird) cannot discover the server.
- **Large uploads** — default `client_max_body_size 1m` returns `413`; proxying buffers the whole body and can return `504` or write 0-byte files when chunked transfer encoding is used.
- **iOS/Safari “Connection Closed”** — the upstream sends an `Upgrade` header that mobile clients cannot handle; it must be hidden.
- **Reverse proxy headers** — without `trusted_proxies`, `overwriteprotocol`, and `X-Forwarded-Proto`, Nextcloud generates `http://` links and rejects WebDAV clients.

## Working Config (Nginx 1.26 / 1.27+)

```nginx
upstream php-handler {
    server 127.0.0.1:9000;
    # server unix:/run/php/php8.2-fpm.sock;
}

server {
    listen 80;
    listen [::]:80;
    server_name cloud.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name cloud.example.com;

    ssl_certificate     /etc/letsencrypt/live/cloud.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cloud.example.com/privkey.pem;

    root /var/www/nextcloud;

    # Large uploads (matches 2G verification test below)
    client_max_body_size 10G;
    client_body_timeout 300s;

    fastcgi_buffers 64 4K;

    # HSTS (uncomment once HTTPS works on all subdomains)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # --- CalDAV / CardDAV auto-discovery ---
    location ^~ /.well-known {
        location = /.well-known/carddav {
            return 301 /remote.php/dav/;
        }
        location = /.well-known/caldav {
            return 301 /remote.php/dav/;
        }
        location /.well-known/acme-challenge {
            try_files $uri $uri/ =404;
        }
        location /.well-known/pki-validation {
            try_files $uri $uri/ =404;
        }
        return 301 /index.php$request_uri;
    }

    # --- Microsoft DAV clients ---
    location = / {
        if ($http_user_agent ~ ^DavClnt) {
            return 302 /remote.php/webdav/$is_args$args;
        }
    }

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # --- Block internal paths ---
    location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)(?:$|/) {
        return 404;
    }
    location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
        return 404;
    }

    # --- PHP-FPM (must come before static asset locations) ---
    location ~ \.php(?:$|/) {
        rewrite ^/(?!index|remote|public|cron|status|ocs\/v[12]|ocs-provider\/.+|core\/ajax\/update|updater\/.+|.+\/richdocumentscode(_arm64)?\/proxy) /index.php$request_uri;

        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        set $path_info $fastcgi_path_info;

        try_files $fastcgi_script_name =404;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $path_info;
        fastcgi_param HTTPS on;

        fastcgi_pass php-handler;

        # PHP-FPM does not support chunked transfer encoding.
        # Keep this on, otherwise WebDAV uploads create 0-byte files.
        fastcgi_request_buffering on;
        fastcgi_read_timeout 3600s;
        fastcgi_send_timeout 3600s;
        fastcgi_connect_timeout 60s;
        fastcgi_max_temp_file_size 0;
    }

    # --- Static assets ---
    location ~ \.(?:css|js|mjs|svg|gif|ico|jpg|png|webp|wasm|tflite|map|ogg|flac|mp4|webm)$ {
        try_files $uri /index.php$request_uri;
        add_header Cache-Control "public, max-age=15778463" always;
        add_header Referrer-Policy "no-referrer" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Permitted-Cross-Domain-Policies "none" always;
        add_header X-Robots-Tag "noindex, nofollow" always;
        access_log off;
    }

    location ~ \.(otf|woff2?)$ {
        try_files $uri /index.php$request_uri;
        expires 7d;
        access_log off;
    }

    # --- Old WebDAV path redirect ---
    location /remote {
        return 301 /remote.php$request_uri;
    }

    # --- Front controller ---
    location / {
        try_files $uri $uri/ /index.php$request_uri;
    }

    # Hide Upgrade header — prevents "Connection Closed" on iOS/Safari
    proxy_hide_header Upgrade;
}
```

In `config/config.php`, tell Nextcloud it is behind a trusted proxy:

```php
<?php
$CONFIG = array (
  'trusted_proxies' => ['10.0.0.1'],
  'overwriteprotocol' => 'https',
  'overwrite.cli.url' => 'https://cloud.example.com',
);
```

## If Nginx Is Only a Reverse Proxy in Front of Another Nginx

Put the `.well-known` redirects and `proxy_hide_header Upgrade` in the **frontend** proxy, and disable response buffering so large downloads do not hit the default 1 GB limit:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name cloud.example.com;

    ssl_certificate     /etc/letsencrypt/live/cloud.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cloud.example.com/privkey.pem;

    client_max_body_size 10G;

    location / {
        proxy_pass http://nextcloud-backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Let the backend stream large uploads/downloads
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_max_temp_file_size 0;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location = /.well-known/carddav {
        return 301 $scheme://$host/remote.php/dav/;
    }
    location = /.well-known/caldav {
        return 301 $scheme://$host/remote.php/dav/;
    }

    proxy_hide_header Upgrade;
}
```

If the frontend is managed by a control panel (Nginx Proxy Manager, Cloudflare), set `client_max_body_size` and `proxy_hide_header Upgrade` in the panel’s advanced config instead.

## What to Customize

- **`root /var/www/nextcloud`** — path to the Nextcloud installation on the server running PHP-FPM.
- **`ssl_certificate` / `ssl_certificate_key`** — point to your actual certificate files (Let's Encrypt `fullchain.pem`/`privkey.pem` or your CA).
- **`php-handler`** — use `127.0.0.1:9000` or the Unix socket of your PHP-FPM pool.
- **`client_max_body_size`** — match the largest upload you allow (default here is `10G` so the 2G test passes).
- **`trusted_proxies` / `overwriteprotocol`** — required when TLS is terminated by Nginx; without them Nextcloud generates `http://` links and DAV clients fail to connect.
- **`fastcgi_request_buffering on`** — keep it enabled; setting it to `off` is a known cause of 0-byte files with chunked uploads.
- **`proxy_hide_header Upgrade`** — only needed when Nextcloud sits behind another proxy; put it on that proxy, not on the PHP-FPM server.
- **`resolver`** — if the backend is a Docker container name that can change IP, add `resolver 127.0.0.11 valid=10s;` and use a variable in `proxy_pass`.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. CalDAV/CardDAV redirects must return 301 to /remote.php/dav/
curl -I https://cloud.example.com/.well-known/caldav
curl -I https://cloud.example.com/.well-known/carddav

# 3. WebDAV endpoint responds (401 without auth is expected, not 404)
curl -I https://cloud.example.com/remote.php/dav/

# 4. Upload a 2G file and confirm no 413/504 in Nginx error log
truncate -s 2G /tmp/testfile && curl -T /tmp/testfile -u user:pass https://cloud.example.com/remote.php/dav/files/user/testfile

# 5. On iOS/macOS, add the account via CalDAV URL https://cloud.example.com — discovery should succeed
```

## Checklist If Something Still Fails

- [ ] **413 on upload** — `client_max_body_size` is too small, or a frontend proxy (Cloudflare, load balancer) has its own lower limit.
- [ ] **504 on large upload** — raise `fastcgi_read_timeout`, `proxy_read_timeout`, and PHP `max_execution_time`; chunked upload MOVE requests often time out at 60s.
- [ ] **0-byte files on WebDAV** — `fastcgi_request_buffering off` is set. Set it to `on`; PHP-FPM requires a Content-Length header and cannot handle chunked transfer encoding.
- [ ] **CalDAV/CardDAV discovery fails** — the `/.well-known/caldav` and `/.well-known/carddav` redirects are missing on the frontend proxy, or Nextcloud is behind a proxy and the redirects are on the backend instead of the frontend.
- [ ] **iOS shows “Connection Closed”** — `proxy_hide_header Upgrade;` is missing on the reverse proxy in front of Nextcloud.
- [ ] **Redirects point to `http://`** — `overwriteprotocol` is not set to `https` in `config.php`, or `X-Forwarded-Proto` is missing from the proxy.
- [ ] **502 Bad Gateway** — PHP-FPM socket/port in `php-handler` does not match the actual listener, or Nextcloud is unreachable from the proxy.
- [ ] **Download stops at 1 GB** — `proxy_buffering` is on with the default `proxy_max_temp_file_size 1g`; set `proxy_buffering off` or raise the limit on the frontend proxy.