---
slug: docker-dynamic-upstream
title: "Nginx + Docker: Container Changed IP, and Nginx Sends Traffic to the Old One"
problem: "After a container restart, the backend gets a new IP, while Nginx keeps routing to the old one and returns 502."
tags: ["docker", "proxy_pass", "resolver"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

With a static `proxy_pass`, Nginx resolves the hostname once at startup or `reload` and caches the IP in memory. If a Docker container is recreated, it receives a new IP while Nginx continues sending requests to the old address—resulting in a `502 Bad Gateway` at best, or routing traffic to another container that took over the old IP at worst.

## Working Config

```nginx
events {}

http {
    # Docker's embedded DNS in a user-defined network
    resolver 127.0.0.11 valid=10s ipv6=off;
    resolver_timeout 5s;

    server {
        listen 80;

        location / {
            # Using a variable forces Nginx to resolve the hostname dynamically
            set $backend app:8080;
            proxy_pass http://$backend;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

## Modern Approach (Nginx 1.27.3+)

Recent versions of Nginx OSS introduced the `resolve` parameter directly inside `upstream`—no variables or `set` required:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
resolver_timeout 5s;

upstream app_backend {
    zone app_backend 64k;
    server app:8080 resolve;
}

server {
    listen 80;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

## What to Customize

- `app:8080` — the service name in `docker-compose.yml` and the container's internal port.
- `valid=10s` — DNS cache TTL; 5–10 seconds is a sensible balance.
- `ipv6=off` — remove this if your Docker network uses IPv6.
- In the variable-based approach, do not append a path after `$backend` (e.g., `/api`), or Nginx will stop concatenating URIs properly.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Force-recreate the backend container (assigning a new IP) and confirm 200 OK without reloading Nginx
docker compose up -d --force-recreate app && sleep 11 && curl -I http://localhost/
```

## Checklist If You Still Get 502

- [ ] Missing `resolver` — Nginx will fail with `no resolver defined to resolve`.
- [ ] Static `proxy_pass` is still used — the IP will be cached at startup.
- [ ] Containers are on different networks — check with `docker inspect` that Nginx and the backend share the same user-defined network.
- [ ] Nginx is using `network_mode: host` — `127.0.0.11` is unavailable there; use the host's DNS instead.
- [ ] In Kubernetes, replace `127.0.0.11` with your cluster DNS IP (usually `10.96.0.10`).