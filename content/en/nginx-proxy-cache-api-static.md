---
slug: nginx-proxy-cache-api-static
title: "Nginx Proxy Cache: Cache API Responses and Static Assets with use_stale"
problem: "Backend API responses and static files hit the origin on every request because proxy_cache is not configured, or the cache serves stale data during outages without use_stale."
tags: ["cache", "proxy_cache", "api", "static", "use_stale", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## What's the Problem

Nginx `proxy_cache` can store upstream responses on disk and serve them without hitting the backend. Most setups fail for one of these reasons:

- **Cache never hits** — `proxy_cache` is not enabled in the `location`, or the cache path is declared in the wrong context (it must be in `http {}`).
- **API responses are cached for logged-in users** — `proxy_cache_key` does not include the user identity, or `proxy_cache_bypass`/`proxy_no_cache` are missing.
- **Cache stampede** — dozens of concurrent requests for the same expired item all hit the backend; `proxy_cache_lock` is not set.
- **Stale data during outages** — when the backend returns 5xx or times out, Nginx returns an error instead of the last valid cached response; `proxy_cache_use_stale` is missing.
- **Cache never refreshes** — `proxy_cache_background_update` and `proxy_cache_use_stale updating` are not enabled, so the first request after expiry waits for the backend.

## Working Config (Nginx 1.26 / 1.27+)

All `proxy_cache_path` and `map` directives go in the `http` context.

```nginx
# Cache zone on disk (metadata in shared memory, data on disk)
proxy_cache_path /var/cache/nginx/apicache
    levels=1:2
    keys_zone=apicache:100m
    max_size=2g
    inactive=60m
    use_temp_path=off;

# Bypass cache for authenticated requests
map $http_authorization $skip_cache_auth {
    default 0;
    ~.      1;
}

# Bypass cache for requests that ask for no-cache
map $arg_nocache $skip_cache_arg {
    default 0;
    ~.      1;
}

upstream api_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    listen [::]:80;
    server_name api.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # Cache key: scheme, method, host, full URI (including query string)
    proxy_cache_key "$scheme$request_method$host$request_uri";

    # Static assets — long cache, immutable
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|webp|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
        try_files $uri =404;
    }

    # API — cache GET responses, bypass authenticated requests
    location /api/ {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Enable cache
        proxy_cache apicache;
        proxy_cache_valid 200 301 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_valid any 5m;

        # Bypass for auth and explicit no-cache requests
        proxy_cache_bypass $skip_cache_auth $skip_cache_arg;
        proxy_no_cache  $skip_cache_auth $skip_cache_arg;

        # Serve stale on backend errors / timeouts
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_background_update on;

        # Prevent cache stampede
        proxy_cache_lock on;
        proxy_cache_lock_timeout 5s;
        proxy_cache_lock_age 10s;

        # Revalidate with If-None-Match / If-Modified-Since
        proxy_cache_revalidate on;

        # Debug header: HIT / MISS / BYPASS / EXPIRED / STALE / UPDATING / REVALIDATED
        add_header X-Cache-Status $upstream_cache_status always;
    }
}
```

## What to Customize

- **`proxy_cache_path`** — directory, `keys_zone` size (`100m`), `max_size` (`2g`), `inactive` (`60m`). The cache directory must be writable by the Nginx worker user: `sudo mkdir -p /var/cache/nginx/apicache && sudo chown www-data:www-data /var/cache/nginx/apicache`.
- **`proxy_cache_key`** — by default Nginx uses the URI; adding `$scheme$request_method$host` prevents collisions between hosts/methods. Include cookies or headers in the key only if the response varies per user.
- **`proxy_cache_valid`** — `200 301 302 10m` for successful responses; `404 1m` to cache misses; `any 5m` as a fallback.
- **`proxy_cache_use_stale`** — serve expired content when the backend returns `error`, `timeout`, `http_500`–`504`, or while an `updating` subrequest is in progress.
- **`proxy_cache_background_update on`** — return the stale response immediately and refresh the cache asynchronously.
- **`proxy_cache_lock on`** — only one request per cache key goes upstream on a miss; others wait. `proxy_cache_lock_timeout 5s` and `proxy_cache_lock_age 10s` bound the wait.
- **`proxy_cache_bypass` / `proxy_no_cache`** — bypass authenticated requests (`$http_authorization`) and explicit `?nocache` requests. Both directives must use the same variables so bypassed responses are not stored.
- **`proxy_cache_revalidate on`** — sends `If-Modified-Since` / `If-None-Match` to the backend when the cache entry is expired, allowing a `304 Not Modified` instead of a full response.
- **`$upstream_cache_status`** — debug header values: `MISS`, `BYPASS`, `EXPIRED`, `STALE`, `UPDATING`, `REVALIDATED`, `HIT`.

## Verify It Works

```bash
# 1. Create the cache directory
sudo mkdir -p /var/cache/nginx/apicache
sudo chown www-data:www-data /var/cache/nginx/apicache

# 2. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 3. First request should be MISS, second should be HIT
curl -I https://api.example.com/api/items | grep -i X-Cache-Status
curl -I https://api.example.com/api/items | grep -i X-Cache-Status

# 4. Authenticated request must bypass the cache
curl -I -H "Authorization: Bearer test" https://api.example.com/api/items | grep -i X-Cache-Status

# 5. Stale on backend error: stop the backend and request again
sudo systemctl stop api_backend
curl -I https://api.example.com/api/items | grep -i X-Cache-Status
sudo systemctl start api_backend

# 6. Static assets are served directly with a long cache
curl -I https://api.example.com/assets/app.js | grep -i Cache-Control
```

Expected: `MISS` then `HIT` for anonymous requests; `BYPASS` for authenticated; `STALE` when the backend is down and a valid cache entry exists.

## Checklist If Something Still Fails

- [ ] **`X-Cache-Status` always `MISS`** — `proxy_cache` is not set in the location, the cache directory is missing/unwritable, or the response has `Cache-Control: no-store`/`private` and `proxy_ignore_headers` is not configured.
- [ ] **`X-Cache-Status` always `BYPASS`** — `proxy_cache_bypass` matches every request; check the `map` regexes (e.g. `$http_authorization` is present on all requests).
- [ ] **Authenticated users see cached data** — `proxy_cache_bypass` and `proxy_no_cache` are missing `$http_authorization`, or the cache key does not include the user identity.
- [ ] **502/504 during a backend outage instead of stale** — `proxy_cache_use_stale` does not list the relevant condition (`error`, `timeout`, `http_502`), or the cache entry has already been evicted by `inactive`.
- [ ] **All requests hit the backend after expiry** — `proxy_cache_lock` is off, so every concurrent request triggers a separate upstream fetch.
- [ ] **`unknown "apicache" zone` on `nginx -t`** — `proxy_cache_path` is declared inside `server` instead of `http`.
- [ ] **Cache never refreshes after backend recovery** — `proxy_cache_background_update` is off or `proxy_cache_use_stale updating` is missing.
- [ ] **Static files still hit the backend** — the static `location ~* \.(css|js|...)` block is missing or the request never reaches it because of a conflicting regex.