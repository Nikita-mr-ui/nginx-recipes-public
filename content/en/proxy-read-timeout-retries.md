---
slug: proxy-read-timeout-retries
title: "proxy_read_timeout: Why 504 Waits Twice as Long and Hits Two Backends"
problem: "With a 3s timeout, the user gets a 504 after 6s, and a slow GET executes on both upstream servers."
tags: ["timeout", "upstream", "proxy_read_timeout"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

By default, Nginx sets `proxy_next_upstream error timeout`. If the first backend fails to respond within `proxy_read_timeout`, Nginx treats it as an error and retries the request on the second server in the `upstream`. Idempotent methods (`GET`, `LOCK`, `PATCH`) can be retried by default, whereas `POST` cannot. As a result, the timeouts add up: 3s on the first + 3s on the second = 6s, and a slow GET ends up running on both backends.

## Working Config

```nginx
upstream api {
    server 10.0.0.11:3000 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=10s;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://api;
        proxy_connect_timeout 3s;
        proxy_read_timeout 10s;

        # Retry only on connection errors, not on timeouts
        proxy_next_upstream error;
    }

    # Separate route for intentionally long-running requests
    location /slow {
        proxy_pass http://api;
        proxy_connect_timeout 3s;
        proxy_read_timeout 60s;
        proxy_next_upstream error;
    }
}
```

## Useful Log Format for Diagnostics

```nginx
log_format upstream_timing '$request_method $request_uri $status '
    'total=$request_time upstream=[$upstream_addr] '
    'times=[$upstream_response_time] codes=[$upstream_status]';

access_log /var/log/nginx/access.log upstream_timing;
```

If `$upstream_addr` shows two comma-separated IPs, the request was already sent to two backends. In that case, `$upstream_status` will contain `504, 504`.

## What to Customize

- `proxy_next_upstream error;` — remove `timeout` if you don't want slow requests duplicated onto another server.
- `proxy_read_timeout` — this is an idle timeout between successive read operations, not the total response generation time. As long as the backend keeps sending data, the timer resets (important for SSE and streaming).
- `proxy_connect_timeout` — how long to wait to establish a TCP connection with the backend.
- `max_fails` and `fail_timeout` — passive health-check settings controlling how many failures remove a server from the pool and for how long.
- If you do want timeout retries for idempotent GETs, add `timeout` intentionally and account for doubled wait times.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Measure total response time on a slow endpoint (must match 1x proxy_read_timeout, not 2x)
curl -o /dev/null -s -w "HTTP %{http_code} in %{time_total}s\n" -H "Host: example.com" http://127.0.0.1/slow

# 3. Check access log to verify only one upstream IP handled the request
tail -n 1 /var/log/nginx/access.log
```

## Checklist If 504 Still Behaves Strangely

- [ ] 504 arrives after exactly 2× `proxy_read_timeout` — inspect `$upstream_addr` and `proxy_next_upstream`.
- [ ] POST is not retried by default — this protects against duplicates; for idempotent requests, you can adjust this via `proxy_next_upstream`.
- [ ] No response at all before 504 — check whether the backend stalls before sending headers (the timeout triggers specifically on read inactivity).
- [ ] A long response streaming periodic chunks shouldn't hit `proxy_read_timeout`, though it may hit `send_timeout` if the client is slow.
- [ ] If there is a load balancer or CDN in front of Nginx, check their timeouts too.