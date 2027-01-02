---
slug: nginx-php-fpm-laravel-symfony
title: "Nginx + PHP-FPM for Laravel and Symfony: Front Controller, Security, and 502 Fixes"
problem: "Laravel or Symfony returns 404 on every route except the homepage, exposes .env or other PHP files, or intermittently returns 502 because Nginx and PHP-FPM disagree on the socket or front-controller path."
tags: ["php", "php-fpm", "laravel", "symfony", "fastcgi", "502", "404"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-01"
---

## What's the Problem

Both Laravel and Symfony use the **front controller** pattern: every request that is not an existing static file must be routed to `public/index.php`, and no other `.php` file may be executed. Common failures behind Nginx:

- **404 on every route except `/`** — `try_files` is missing or points to the wrong fallback; Nginx serves only files that physically exist.
- **`.env` or `composer.json` downloadable** — `root` points to the project root instead of `public/`.
- **Other `.php` files executable** — a loose `location ~ \.php$` without a guard lets PHP-FPM run arbitrary scripts.
- **502 Bad Gateway** — wrong `fastcgi_pass` socket/port, PHP-FPM not running, socket permissions, or `SCRIPT_FILENAME` pointing at a symlink that PHP-FPM cannot resolve.
- **`Primary script unknown` in PHP-FPM log** — `SCRIPT_FILENAME` is built from `$document_root` instead of `$realpath_root` when the project is deployed via symlinks.

The frameworks differ in one line: Laravel's `try_files` fallback is `/index.php?$query_string`, Symfony's is `/index.php$is_args$args`.

## Working Config (Nginx 1.26 / 1.27+)

### Laravel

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

    root /var/www/app/public;
    index index.php;

    charset utf-8;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Laravel front controller
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # Only the front controller may be executed
    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;

        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;

        fastcgi_hide_header X-Powered-By;
        internal;
    }

    # Block every other .php file
    location ~ \.php$ {
        return 404;
    }

    # Block dotfiles (.env, .git, .htaccess) but keep ACME
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

### Symfony

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    root /var/www/project/public;
    index index.php;

    location / {
        # Symfony front controller
        try_files $uri /index.php$is_args$args;
    }

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;

        internal;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

In both cases the PHP-FPM pool must listen on the same socket/port:

```ini
; /etc/php/8.3/fpm/pool.d/www.conf
[www]
user = www-data
group = www-data
listen = /var/run/php/php8.3-fpm.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660
```

## What to Customize

- **`root`** — always the `public/` directory, never the project root. Both frameworks expose `index.php` from `public/`.
- **`try_files` fallback** — Laravel: `/index.php?$query_string`; Symfony: `/index.php$is_args$args`. Symfony's variant also works for Laravel, but Laravel's `?$query_string` is the documented form.
- **`fastcgi_pass`** — socket path (`unix:/var/run/php/php8.3-fpm.sock`) or TCP (`127.0.0.1:9000`). It must match the PHP-FPM pool's `listen` directive and PHP version.
- **`$realpath_root`** — use it for `SCRIPT_FILENAME` when the application is deployed via symlinks (Capistrano, Envoyer, Deployer). With a non-symlinked root, `$document_root` is fine.
- **`internal`** on the front-controller location — blocks direct external access to `/index.php/...` URIs while still allowing the internal redirect from `try_files`.
- **`location ~ \.php$ { return 404; }`** — mandatory. Without it, any `.php` file inside `public/` becomes executable.
- **`location ~ /\.(?!well-known).*`** — blocks `.env`, `.git`, `.htaccess` but keeps Let's Encrypt validation working.
- **`fastcgi_hide_header X-Powered-By`** — removes the PHP version header; optional but recommended.
- **Docker** — if Nginx and PHP-FPM are separate containers, the Unix socket does not exist in the Nginx container; use `fastcgi_pass php:9000;` and a shared network.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Front controller: a route that has no physical file must return 200, not 404
curl -I https://app.example.com/login
curl -I https://app.example.com/api/health

# 3. .env and composer.json must not be downloadable
curl -I https://app.example.com/.env
curl -I https://app.example.com/composer.json

# 4. Arbitrary PHP files must return 404
curl -I https://app.example.com/index.php
curl -I https://app.example.com/phpinfo.php

# 5. PHP-FPM connectivity: no "connect() failed" or "Primary script unknown" in logs
sudo journalctl -u php8.3-fpm --since "5 min ago" | tail -n 20
sudo tail -n 20 /var/log/nginx/error.log

# 6. Socket exists and is owned by the web user
ls -l /var/run/php/php8.3-fpm.sock
```

## Checklist If Something Still Fails

- [ ] **404 on every route except `/`** — `try_files` fallback is missing or points to a file that does not exist; Laravel needs `/index.php?$query_string`, Symfony `/index.php$is_args$args`.
- [ ] **502 Bad Gateway** — `fastcgi_pass` points to a socket/port PHP-FPM is not listening on, or PHP-FPM is not running (`systemctl status php8.3-fpm`).
- [ ] **502 with `Permission denied` on the socket** — socket owner/group/mode in the FPM pool must match the Nginx worker user (usually `www-data`).
- [ ] **`Primary script unknown` in PHP-FPM log** — `SCRIPT_FILENAME` uses `$document_root` with a symlinked root; switch to `$realpath_root`.
- [ ] **`.env` downloadable** — `root` points to the project root instead of `public/`, or the dotfiles block is missing.
- [ ] **Any `.php` file executes** — the `location ~ \.php$ { return 404; }` guard is missing or the front-controller regex is too broad.
- [ ] **Docker: 502 and the socket is missing in the Nginx container** — Unix sockets are not shared between containers; use `fastcgi_pass php:9000;`.
- [ ] **404 on static assets under `/build` or `/bundles`** — a dedicated `location` with `try_files $uri =404;` is missing; Symfony docs recommend it for asset directories.