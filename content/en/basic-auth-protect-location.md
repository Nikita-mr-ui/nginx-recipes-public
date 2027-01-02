---
slug: basic-auth-protect-location
title: "Nginx Basic HTTP Authentication: Protect a Location with auth_basic"
problem: "You need to password-protect an admin panel, staging site, or a specific location, and after editing htpasswd Nginx keeps accepting the old password."
tags: ["auth", "basic-auth", "htpasswd", "security"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

Nginx `auth_basic` validates the `Authorization: Basic ...` header against a file produced by `htpasswd` or `openssl passwd`. Common pitfalls:

- **The `htpasswd` file lives inside the docroot** and is downloadable over HTTP — passwords in plain base64 and hashes leak.
- **The file was created via `openssl passwd` without an algorithm prefix** — Nginx cannot parse it and returns `401` for any password.
- **Editing `htpasswd` without a `reload`** — Nginx reads the file once when the worker loads, so old accounts keep working.
- **`auth_basic` is not reset inside a `location`** — when inherited from `server`, it locks down the whole site, including static files and health checks.
- **`401` instead of `403`** on an unauthorized request — the user gets a browser dialog when a plain deny was expected.

## Working Config

```nginx
# /etc/nginx/conf.d/admin.example.com.conf

server {
    listen 80;
    server_name admin.example.com;
    root /var/www/admin;

    # Public part — health check and static assets without a password
    location = /healthz {
        auth_basic off;
        access_log off;
        return 200 "ok\n";
    }

    # Lock the admin area: everything except /healthz requires a password
    location / {
        auth_basic           "Admin area";
        auth_basic_user_file /etc/nginx/.htpasswd_admin;

        # Extra layer: allow only the office subnet
        # allow 10.0.0.0/8;
        # deny  all;

        try_files $uri $uri/ /index.html;
    }

    # Admin API — separate realm and separate password file
    location /api/admin/ {
        auth_basic           "Admin API";
        auth_basic_user_file /etc/nginx/.htpasswd_api;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Creating the password file (recommended: `htpasswd`):

```bash
# First user (creates the file with bcrypt)
sudo htpasswd -cB /etc/nginx/.htpasswd_admin alice

# Subsequent users (no -c, otherwise the file is overwritten)
sudo htpasswd -B /etc/nginx/.htpasswd_admin bob

# Permissions: owned by root, group nginx, readable by workers only
sudo chown root:nginx /etc/nginx/.htpasswd_admin
sudo chmod 640 /etc/nginx/.htpasswd_admin

# Always reload after editing the file
sudo nginx -t && sudo systemctl reload nginx
```

If `htpasswd` is not available (minimal image), use `openssl`:

```bash
# Important: the -apr1 or -6 prefix at the start of the hash — without it Nginx rejects the entry
printf 'alice:%s\n' "$(openssl passwd -apr1 'S3cureP@ss')" | sudo tee /etc/nginx/.htpasswd_admin >/dev/null
```

Why it works:

- **`htpasswd -B`** generates bcrypt (`$2y$...`) — brute-force resistant, unlike `MD5`/`apr1`.
- **File outside the docroot** (`/etc/nginx/.htpasswd_admin`, not `/var/www/...`) — cannot be downloaded over HTTP even if a rule is missed.
- **`auth_basic off;` in `location = /healthz`** — cancels inheritance from `server`, otherwise health checks start returning `401` and the load balancer drains the node.
- **Separate `auth_basic_user_file`** for different `location` blocks — API users never overlap with admin users.
- **Permissions `root:nginx` / `640`** — the worker can read the file, other system users cannot.

## What to Customize

- **`server_name`** and **`root`** — set your domain and docroot.
- **`auth_basic_user_file`** — absolute path to the file; a relative path resolves against `prefix` (usually `/etc/nginx/`), so always use the full path.
- **Realm string** (`"Admin area"`) — shown in the browser dialog; irrelevant for API clients, make it human-friendly.
- **`htpasswd -B` vs `-s`** — `-B` (bcrypt) is preferred; `-s` (SHA-1) works but is weaker.
- **`allow`/`deny`** — extra IP-based layer; uncomment if the admin panel is only reachable from the office or VPN.
- **`auth_basic off;`** — put it in every public `location`, otherwise the `server`-level directive is inherited and locks the public part too.
- **One `htpasswd` per `location`** — easier rotation: delete the file to disable access to one section without touching the rest.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Without credentials: expect 401 and WWW-Authenticate: Basic realm="..."
curl -i -H "Host: admin.example.com" http://127.0.0.1/

# 3. With the correct password: expect 200 (or 404 if the file is missing — but never 401)
curl -i -u alice:S3cureP@ss -H "Host: admin.example.com" http://127.0.0.1/

# 4. With the wrong password: expect 401 again
curl -i -u alice:wrong -H "Host: admin.example.com" http://127.0.0.1/

# 5. The public health check must answer 200 without a password
curl -i -H "Host: admin.example.com" http://127.0.0.1/healthz
```

## Checklist If Auth Still Fails

- [ ] The `htpasswd` file lives inside the docroot — move it to `/etc/nginx/` and verify `curl http://.../.htpasswd_admin` returns `403`/`404`.
- [ ] Line format is `user:hash` on a single line, no spaces around the colon, file ends with `\n`.
- [ ] The hash was created without an algorithm prefix (`openssl passwd` without `-apr1`/`-6`) — Nginx silently skips such entries and returns `401` for every password.
- [ ] No `reload` after editing the file — Nginx keeps the `htpasswd` content in worker memory until restarted or reloaded.
- [ ] Permissions prevent the worker from reading the file — `error.log` shows `open() ".../.htpasswd_admin" failed (13: Permission denied)` and the browser gets `401`.
- [ ] `auth_basic` is inherited from `server` and blocks the health check — add `auth_basic off;` to the public `location`.
- [ ] `401` on every request, including static assets — you forgot `auth_basic off;` in a `location` that should stay open.
- [ ] The API client does not send `Authorization` — use `curl -u user:pass`, and for `fetch` send `headers: { Authorization: 'Basic ' + btoa(user + ':' + pass) }`.
- [ ] You want `403` instead of `401` for unauthorized requests — Nginx does not do this natively; use `error_page 401 =403 /403.html;` or a proxy layer in front.