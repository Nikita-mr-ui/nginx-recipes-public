---
slug: nginx-wordpress-fastcgi-cache
title: "WordPress Behind Nginx: fastcgi_cache with Admin and Logged-in Bypass"
problem: "WordPress works behind Nginx, but every request hits PHP because fastcgi_cache is not configured, or /wp-admin/ and logged-in users get cached and see stale pages."
tags: ["wordpress", "fastcgi_cache", "php-fpm", "cache", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## What's the Problem

WordPress renders every page through PHP, so without a FastCGI cache Nginx forwards each request to PHP-FPM — slow under load and easy to overload. `fastcgi_cache` fixes that, but a naive setup breaks the site:

- **Admin area cached** — `/wp-admin/` and `wp-login.php` must never be served from cache; otherwise you see stale dashboards and broken nonces.
- **Logged-in users get cached pages** — WordPress sets `wordpress_logged_in_*` cookies; without a bypass those users receive anonymous cached HTML.
- **Cache never hits** — WordPress sends `Set-Cookie` and `Cache-Control` headers on most responses; Nginx refuses to cache them unless `fastcgi_ignore_headers` is set.
- **Cache stampede** — many simultaneous requests to an expired page all hit PHP; `fastcgi_cache_lock` prevents that.
- **Static assets also go through PHP** — missing static `location` blocks make the site even slower.

## Working Config (Nginx 1.26 / 1.27+)

These `map` and `fastcgi_cache_path` directives must be in the `http` context (e.g. `/etc/nginx/conf.d/wordpress.conf`):

```nginx
# Cache zone on disk
fastcgi_cache_path /var/cache/nginx/wpcache levels=1:2 keys_zone=wpcache:100m inactive=60m max_size=1g;
fastcgi_cache_key "$scheme$request_method$host$request_uri";

# Bypass cache for admin, login, REST API and previews
map $request_uri $skip_cache_uri {
    default 0;
    ~*/wp-admin/       1;
    ~*wp-login\.php    1;
    ~*/wp-json/        1;
    ~*preview=true     1;
    ~*nocache          1;
}

# Bypass cache for logged-in users and shoppers
map $http_cookie $skip_cache_cookie {
    default 0;
    ~*wordpress_logged_in       1;
    ~*comment_author            1;
    ~*wp-settings               1;
    ~*woocommerce_items_in_cart 1;
    ~*woocommerce_cart_hash     1;
    ~*wordpress_no_cache        1;
}

server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/wordpress;
    index index.php index.html;
    charset utf-8;

    client_max_body_size 64m;

    # Static assets served directly, never through PHP
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|webp|woff|woff2|ttf|eot)$ {
        expires 30d;
        access_log off;
        try_files $uri =404;
    }

    location = /favicon.ico { log_not_found off; access_log off; }
    location = /robots.txt  { allow all; log_not_found off; access_log off; }

    # Never allow PHP execution inside uploads
    location ~* /(?:uploads|files)/.*\.php$ {
        deny all;
    }

    # Protect sensitive files
    location = /wp-config.php { deny all; }
    location = /xmlrpc.php   { deny all; }

    # WordPress front controller
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP-FPM with FastCGI cache
    location ~ \.php$ {
        try_files $uri =404;

        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;
        fastcgi_param PATH_INFO       $fastcgi_path_info;

        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;

        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        fastcgi_busy_buffers_size 64k;

        fastcgi_read_timeout 60s;
        fastcgi_send_timeout 60s;
        fastcgi_connect_timeout 60s;

        # FastCGI cache
        fastcgi_cache wpcache;
        fastcgi_cache_valid 200 301 302 1h;
        fastcgi_cache_methods GET HEAD;
        fastcgi_cache_bypass $skip_cache_uri $skip_cache_cookie;
        fastcgi_no_cache  $skip_cache_uri $skip_cache_cookie;
        fastcgi_cache_use_stale error timeout updating http_500 http_503;
        fastcgi_cache_lock on;
        fastcgi_cache_background_update on;
        fastcgi_cache_revalidate on;

        # Critical: ignore WordPress headers that would disable caching
        fastcgi_ignore_headers Cache-Control Expires Set-Cookie;

        fastcgi_hide_header X-Powered-By;

        # Debug header: HIT / MISS / BYPASS / EXPIRED / STALE
        add_header X-FastCGI-Cache $upstream_cache_status always;
    }
}
```

## What to Customize

- **`fastcgi_cache_path`** — directory, zone size (`100m`), `inactive` (60m) and `max_size` (1g). Create the directory and give the web user write access: `sudo mkdir -p /var/cache/nginx/wpcache && sudo chown www-data:www-data /var/cache/nginx/wpcache`.
- **`fastcgi_cache_key`** — includes scheme, method, host and full URI, so different query strings get separate cache entries.
- **`$skip_cache_uri` / `$skip_cache_cookie`** — extend the maps with your plugin cookies (e.g. WooCommerce, membership plugins). Every cookie that makes a page user-specific must be in `$skip_cache_cookie`.
- **`fastcgi_ignore_headers`** — keep `Set-Cookie`, `Cache-Control` and `Expires` ignored; without it WordPress prevents caching. The bypass maps replace the safety that `Set-Cookie` normally provides.
- **`fastcgi_cache_valid`** — 1h is a safe default; lower it for frequently updated sites.
- **`fastcgi_cache_bypass` / `fastcgi_no_cache`** — both must use the same variables so bypassed requests are also not stored.
- **`fastcgi_pass`** — must match your PHP-FPM pool socket/port (`php8.3-fpm.sock` or `127.0.0.1:9000`).
- **`$realpath_root`** — use it when WordPress is deployed via symlinks; otherwise `$document_root` works too.
- **`add_header X-FastCGI-Cache`** — remember that `add_header` inside `location` resets inherited headers from `server`/`http`; if you add security headers in `server`, duplicate them here.

## Verify It Works

```bash
# 1. Create the cache directory
sudo mkdir -p /var/cache/nginx/wpcache
sudo chown www-data:www-data /var/cache/nginx/wpcache

# 2. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 3. First request should be MISS, second should be HIT
curl -I https://example.com/ | grep -i X-FastCGI-Cache
curl -I https://example.com/ | grep -i X-FastCGI-Cache

# 4. Admin and login must bypass the cache
curl -I https://example.com/wp-admin/ | grep -i X-FastCGI-Cache
curl -I https://example.com/wp-login.php | grep -i X-FastCGI-Cache

# 5. Logged-in cookie must bypass the cache
curl -I -H "Cookie: wordpress_logged_in_test=1" https://example.com/ | grep -i X-FastCGI-Cache

# 6. Uploads must not execute PHP
curl -I https://example.com/wp-content/uploads/shell.php
```

Expected: `MISS` then `HIT` for the homepage; `BYPASS` for `/wp-admin/`, `wp-login.php` and logged-in cookie; `403` for PHP in uploads.

## Checklist If Something Still Fails

- [ ] **`X-FastCGI-Cache` always `MISS`** — `fastcgi_cache_path` directory missing/no permissions, or `fastcgi_cache` not set in the PHP location.
- [ ] **`X-FastCGI-Cache` always `BYPASS`** — `$skip_cache_uri` or `$skip_cache_cookie` matches every request; check the map regexes (e.g. a broad `~*wp-` pattern).
- [ ] **Admin area shows stale pages** — `/wp-admin/` is not in `$skip_cache_uri`, or `fastcgi_cache_bypass` is missing.
- [ ] **Logged-in users see cached HTML** — `wordpress_logged_in` is not in `$skip_cache_cookie`, or `fastcgi_no_cache` is missing.
- [ ] **Cache never hits on normal pages** — `fastcgi_ignore_headers` lacks `Set-Cookie`/`Cache-Control`, so WordPress headers disable caching.
- [ ] **502 Bad Gateway** — PHP-FPM socket path/port mismatch or PHP-FPM not running.
- [ ] **`unknown "skip_cache_uri" variable` on `nginx -t`** — the `map` is placed inside `server`; it must be in `http`.
- [ ] **`fastcgi_cache_path` error on reload** — directory does not exist or the worker user cannot write to it.
- [ ] **Nonces or forms break for logged-in users** — they are hitting cached pages; ensure the cookie bypass is active and `fastcgi_no_cache` uses the same maps.
- [ ] **Static files still hit PHP** — the static `location ~* \.(css|js|...)` block is missing or placed after the PHP location with a conflicting regex.