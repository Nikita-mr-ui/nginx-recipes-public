---
slug: security-hardening-hide-headers
title: "Nginx security hardening: block bots, .env, .git and hide version"
problem: "Scanners and bots harvest server info via the Server header, while exposed .env and .git leak secrets and source code."
tags: ["security", "hardening", "bots", "dotfiles", "server_tokens"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

Three common holes in a default Nginx setup:

- **`Server: nginx/1.26.0`** in every response — free reconnaissance for an attacker: they know the exact version and can look up matching CVEs.
- **`.env` and `.git/` inside the docroot** are served like any static file. `/.git/HEAD` and `/.git/config` expose the full commit history and keys, while `.env` contains passwords and API tokens.
- **Automated scanners and AI bots** (`SemrushBot`, `MJ12bot`, `GPTBot`, `Scrapy`, `python-requests`) create parasitic load and scrape your content.

Default `server_tokens on` does not hide the version, and an SPA `try_files $uri $uri/ /index.html` happily serves any existing file, including `.env`.

## Working Config

```nginx
# /etc/nginx/conf.d/security-hardening.conf

# 1. Hide the Nginx version in the Server header and on error pages
server_tokens off;

# 2. Block bots by User-Agent (map is only valid in the http context)
map $http_user_agent $bad_bot {
    default 0;
    ~*(SemrushBot|MJ12bot|AhrefsBot|GPTBot|Scrapy|python-requests|Go-http-client|curl|wget) 1;
}

server {
    listen 80;
    server_name example.com;
    root /var/www/app;

    # Bots get 444 — Nginx drops the connection without a response
    if ($bad_bot) {
        return 444;
    }

    # 3. Deny access to dotfiles and dot-directories (.env, .git, .htaccess, .DS_Store)
    #    Regex locations are evaluated before plain prefix locations, so the SPA fallback cannot intercept
    location ~ /\.(?!well-known) {
        deny all;
        access_log off;
        log_not_found off;
    }

    # 4. Deny backups and dumps that often sit next to application code
    location ~* \.(bak|old|orig|save|swp|sql|db|log|conf|ini|yml|yaml)$ {
        deny all;
        access_log off;
        log_not_found off;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Why it works:

- **`server_tokens off`** removes the version from `Server` and from error page bodies, but keeps the word `nginx`. Removing the header entirely requires `headers-more` (`more_clear_headers Server;`) — optional.
- **`location ~ /\.(?!well-known)`** blocks any path starting with a dot, while allowing `/.well-known/acme-challenge/` so Let's Encrypt renewal keeps working.
- **No `^~` needed**: a regex location wins over a plain prefix `location /`, so the SPA fallback never gets a chance to serve `index.html` for `/.env`.
- **`map` instead of `if`** — compiled once at startup and O(1) per request, whereas `if` with regex re-evaluates on every hit.
- **`return 444`** — an Nginx-specific code: the connection is closed with no response, so the bot does not even get a `403` to learn it was blocked.

## What to Customize

- **`server_name`** and **`root`** — set your domain and docroot path.
- **Bot list** — add or remove UAs inside `map`. For AI crawlers (GPTBot, ClaudeBot, CCBot), one `|`-separated line is enough.
- **`curl`/`wget` in the list** — only keep them if you don't use them for monitoring; otherwise health checks will start returning 444.
- **`return 444` vs `return 403`** — `444` is quieter in logs and harsher for bots; `403` helps when debugging who exactly is being blocked.
- **`server_tokens off`** can be moved into `http {}` to apply it to all virtual hosts at once.
- **`log_not_found off`** in the blocking locations removes scanner noise from `error.log` for repeated `/.env` hits.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Server header must not contain a version (expect "Server: nginx" without "/1.26.0")
curl -I -H "Host: example.com" http://127.0.0.1/

# 3. .env and .git must return 403 (or 444 — then curl returns an empty reply)
curl -I -H "Host: example.com" http://127.0.0.1/.env
curl -I -H "Host: example.com" http://127.0.0.1/.git/HEAD

# 4. A bot must get 444 (curl shows "Empty reply from server" or code 000)
curl -I -H "Host: example.com" -A "SemrushBot" http://127.0.0.1/

# 5. The legitimate /.well-known/acme-challenge/ path must still be reachable
curl -I -H "Host: example.com" http://127.0.0.1/.well-known/acme-challenge/test
```

## Checklist If Something Still Slips Through

- [ ] `map` is declared inside `server` or `location` — it is only valid in the `http` context.
- [ ] `location ~ /\.` swallowed `/.well-known/` — add the `(?!well-known)` negation, otherwise Certbot renewal breaks.
- [ ] The SPA fallback serves `index.html` for `/.env` — the regex location must appear **before** `location /` or win by precedence; check the order and `^~`.
- [ ] `server_tokens off` still leaves the word `nginx` — expected; full removal needs `more_clear_headers Server;` from `headers-more-nginx-module`.
- [ ] Bots still get through — `map` matches on `$http_user_agent`; verify the variable is not overridden and `if ($bad_bot)` sits at the `server` level, not after `try_files`.
- [ ] `nginx -t` fails on `more_clear_headers` — the module is not installed; comment the line out or install `libnginx-mod-http-headers-more-filter`.
- [ ] Blocking `curl`/`wget` breaks monitoring — remove them from the list or add a dedicated health-check `location` with `allow`/`deny`.