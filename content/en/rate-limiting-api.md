---
slug: rate-limiting-api
title: "API Rate Limiting with Nginx: limit_req, burst, and 429"
problem: "You need to rate-limit requests to an API or login form without adding middleware to every application."
tags: ["rate-limit", "security", "api"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-27"
---

## What's the Problem

Nginx can rate-limit requests using `limit_req_zone`. The zone is defined in the `http` context, and the rule is applied inside `location`. Without `burst`, even brief legitimate spikes (such as parallel browser requests) get rejected—and by default, Nginx returns `503 Service Temporarily Unavailable` instead of `429 Too Many Requests`.

## Working Config

```nginx
http {
    # 10 requests per second per IP, 10 MB shared memory zone
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    # Much stricter limit for login/registration
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;

    server {
        listen 80;
        server_name example.com;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            limit_req_status 429;
            limit_req_log_level warn;

            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location = /login {
            limit_req zone=login_limit burst=5 nodelay;
            limit_req_status 429;

            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

## What to Customize

- `rate=10r/s` — the average request rate per key (`$binary_remote_addr` is the client IP).
- `burst=20 nodelay` — allowed spike above the average rate; `nodelay` forwards burst requests immediately instead of delaying them.
- `limit_req_status 429` — returns the proper HTTP status code instead of the default `503`.
- Instead of an IP, you can key on an API key or token (such as `$http_x_api_key` or `$cookie_session`) if users share a NAT.
- If there is a CDN or load balancer in front of Nginx, `$binary_remote_addr` will be the proxy's IP. Configure `set_real_ip_from` and `real_ip_header X-Forwarded-For` (or `CF-Connecting-IP`) so the key uses the real client IP.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Send 25 rapid requests: first ~21 return 200 (rate + burst), excess return 429
for i in $(seq 1 25); do
  curl -s -o /dev/null -w "%{http_code} " -H "Host: example.com" http://127.0.0.1/api/
done && echo ""
```


## Checklist If Rate Limiting Misbehaves

- [ ] `limit_req_zone` is declared only in `http`, never inside `server` or `location`.
- [ ] Response returns `429` instead of `503` — check `limit_req_status 429;`.
- [ ] Do not set `burst=0`, or normal parallel browser requests will start getting rejected.
- [ ] Remember: `rate` must include a unit (`10r/s`, `5r/m`), not just a bare number.
- [ ] If keying by IP behind a proxy, without `real_ip` all clients fall into the same bucket and quickly block each other.