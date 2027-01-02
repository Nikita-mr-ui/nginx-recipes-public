---
slug: nginx-n8n-reverse-proxy
title: "n8n Behind Nginx: WebSocket Editor, Long-Running Workflows, and Large Payloads"
problem: "n8n loads behind Nginx, but the editor shows 'Connection lost', workflows time out with 504, or file uploads fail with 413."
tags: ["n8n", "reverse-proxy", "websocket", "timeout", "uploads"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-30"
---

## What's the Problem

n8n is not a plain HTTP API: the editor maintains a live WebSocket connection to stream execution status, long-running workflows can exceed the default 60-second proxy timeout, and file uploads / large payloads hit the default 1 MB body limit. Without the right proxy headers and timeouts you get:

- **“Connection lost”** — `Upgrade`/`Connection` headers are not forwarded, so the WebSocket handshake fails.
- **504 on long workflows** — Nginx closes the upstream connection after `proxy_read_timeout` (60s by default) while n8n is still executing.
- **413 on uploads** — `client_max_body_size 1m` is lower than the payload you send.
- **Wrong webhook URLs** — n8n generates `http://localhost:5678` links because `N8N_HOST`, `N8N_PROTOCOL`, and `WEBHOOK_URL` are not set.

## Working Config (Nginx 1.26 / 1.27+)

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream n8n {
    server 127.0.0.1:5678;
}

server {
    listen 80;
    listen [::]:80;
    server_name n8n.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name n8n.example.com;

    ssl_certificate     /etc/letsencrypt/live/n8n.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/n8n.example.com/privkey.pem;

    # Matches n8n's default N8N_FORMDATA_FILE_SIZE_MAX (200 MiB)
    client_max_body_size 200m;
    client_body_timeout 300s;

    # HSTS (uncomment once HTTPS works on all subdomains)
    # add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://n8n;
        proxy_http_version 1.1;

        # WebSocket for the editor
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Forward the original request information
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # Long-running workflows
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_connect_timeout 60s;

        # Stream large uploads/downloads without buffering
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_cache off;
        proxy_max_temp_file_size 0;
    }
}
```

In n8n's environment, set:

```env
N8N_HOST=n8n.example.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.example.com/
N8N_PROXY_HOPS=1
N8N_PUSH_BACKEND=websocket
N8N_SECURE_COOKIE=true
# Raise if you need payloads above 16 MiB
# N8N_PAYLOAD_SIZE_MAX=64
# N8N_FORMDATA_FILE_SIZE_MAX=200
```

If n8n sits behind Cloudflare or another CDN, also set `proxy_set_header Origin $scheme://$host;` in the `location` block to avoid the "invalid origin" WebSocket rejection.

## What to Customize

- **`server_name`** and **`ssl_certificate` / `ssl_certificate_key`** — your domain and certificate paths.
- **`client_max_body_size`** — set to `200m` to match n8n's default `N8N_FORMDATA_FILE_SIZE_MAX` (200 MiB). n8n also enforces `N8N_PAYLOAD_SIZE_MAX` (default 16 MiB); raise both sides together if you need larger payloads.
- **`proxy_read_timeout` / `proxy_send_timeout`** — 3600s covers most long workflows; n8n itself has internal execution timeouts.
- **`proxy_buffering off`** — required if you stream SSE or use large file uploads; it also avoids buffering WebSocket frames.
- **`N8N_PROXY_HOPS=1`** — tells n8n it is behind one reverse proxy, so generated URLs use `X-Forwarded-*` values.
- **`N8N_PUSH_BACKEND=websocket`** — makes the editor use WebSocket instead of SSE; keep it if you rely on live execution updates.
- **Do not add `Content-Security-Policy` at the Nginx level** — it applies to every route and can break Chat Trigger, binary previews, and form pages. Use `N8N_CONTENT_SECURITY_POLICY` in n8n instead.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Editor WebSocket handshake: expect 101 Switching Protocols
curl -i -N --max-time 5 \
  -H "Host: n8n.example.com" \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://n8n.example.com/

# 3. Public webhook URL must be https://n8n.example.com/, not http://localhost:5678
curl -s https://n8n.example.com/webhook-test/ | head -c 200

# 4. Upload a file larger than 1 MB and confirm no 413 in the error log
curl -F "file=@/tmp/testfile" https://n8n.example.com/webhook-test/upload
```

## Checklist If Something Still Fails

- [ ] **“Connection lost” in the editor** — `Upgrade`/`Connection` headers missing, `proxy_http_version` not 1.1, or `Origin` header not forwarded when behind a CDN.
- [ ] **504 during a long workflow** — `proxy_read_timeout` is still 60s; raise it in the `location` block.
- [ ] **413 on upload** — `client_max_body_size` too small, or `N8N_PAYLOAD_SIZE_MAX` / `N8N_FORMDATA_FILE_SIZE_MAX` on the n8n side.
- [ ] **Webhook URLs show `localhost:5678`** — `N8N_HOST`, `N8N_PROTOCOL`, and `WEBHOOK_URL` are not set, or `N8N_PROXY_HOPS` is missing.
- [ ] **502 Bad Gateway** — n8n is not listening on `127.0.0.1:5678`, or Nginx cannot reach it in Docker (use the service name instead of `127.0.0.1`).
- [ ] **Large downloads stop at 1 GB** — `proxy_buffering` is on with the default `proxy_max_temp_file_size 1g`; set `proxy_buffering off` or raise the limit.
- [ ] **Editor works but some nodes fail** — a `Content-Security-Policy` was added at the proxy level; move it to `N8N_CONTENT_SECURITY_POLICY` inside n8n.
- [ ] **WebSocket handshake returns 400** — the `Origin` header does not match the public host; set `proxy_set_header Origin $scheme://$host;`.