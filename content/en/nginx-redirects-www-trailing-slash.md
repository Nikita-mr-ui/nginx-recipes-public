---
slug: nginx-redirects-www-trailing-slash
title: "Nginx Redirects: www to Apex, HTTP to HTTPS, and Trailing Slash Without Loops"
problem: "The site is reachable as both http://www.example.com and https://example.com, causing duplicate content in search results, chains of redirects, or redirect loops when www, HTTPS and trailing-slash rules are combined naively."
tags: ["redirects", "301", "www", "https", "trailing-slash", "seo"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## What's the Problem

Browsers and crawlers treat `http://www.example.com/path`, `https://example.com/path` and `https://example.com/path/` as different URLs. Canonicalization should collapse all variants into one target in a **single 301**. Common failures:

- **Redirect chains** — `http://www.example.com/x` → `http://example.com/x` → `https://example.com/x` → `https://example.com/x/` is three hops. Each hop adds latency and wastes crawl budget.
- **Wrong `return` target** — a rule that sends `/foo/` to `/foo` while another sends `/foo` to `/foo/` creates an infinite loop.
- **301 on POST** — `301` makes the browser resend as `GET`. If the method must be preserved, use `308`.
- **Certificate missing a SAN** — an HTTPS `www` request fails TLS before any redirect can happen if the certificate does not cover `www.example.com`.
- **Query string lost** — using `$uri` instead of `$request_uri` (or `$is_args$args`) drops `?a=1`.
- **Global trailing-slash rule with a broad `if`** — matches `/` or already-slashed URLs and triggers loops.

## Working Config (Nginx 1.26 / 1.27+)

The certificate must cover both names, e.g. `certbot -d example.com -d www.example.com`.

```nginx
# 1. HTTP: both names → HTTPS apex in one hop
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    server_tokens off;

    # $request_uri keeps the full path and query string
    return 301 https://example.com$request_uri;
}

# 2. HTTPS www → HTTPS apex
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    return 301 https://example.com$request_uri;
}

# 3. Canonical apex server (serves content)
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Force trailing slash for a route that is NOT a real directory
    # (proxied/SPA paths; for real directories try_files $uri $uri/ does it automatically)
    location = /blog {
        return 301 /blog/$is_args$args;
    }

    # Opposite: strip trailing slash for an exact path
    # location = /about/ {
    #     return 301 /about$is_args$args;
    # }
}
```

Notes on trailing slashes:

- With `try_files $uri $uri/`, Nginx **automatically** redirects `/dir` to `/dir/` when `dir` is a real directory on disk. No explicit rule is needed for static directories.
- For proxied or SPA routes (where `$uri/` does not exist on disk), use an exact-match `location =` for each path you want to canonicalize, as shown with `/blog`.
- Do **not** put a global `if ($request_uri ~ ^(.+)/+$) { return 301 ...; }` unless you test it thoroughly — it can match unintended paths and create loops.

Optional: reject unknown Host headers instead of serving the canonical site:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 444;
}
```

## What to Customize

- **Canonical host** — this config makes `example.com` (apex) canonical and redirects `www` to it. To prefer `www`, swap the two HTTPS server blocks and adjust the HTTP target to `https://www.example.com$request_uri`.
- **Certificate SAN** — must include both `example.com` and `www.example.com`; otherwise HTTPS `www` fails TLS before the redirect.
- **`$request_uri` vs `$is_args$args`** — `$request_uri` preserves both path and query string in one token; use `$is_args$args` when building a *new* path like `/blog/`.
- **301 vs 308** — `301` for GET/SEO canonicalization; `308` when the request method (POST/PUT) must be preserved.
- **Trailing slash policy** — pick one style. For directories, `try_files $uri $uri/` already handles `/dir` → `/dir/`. For proxied routes, use exact-match `location =` rules.
- **Behind a CDN / load balancer that terminates TLS** — Nginx may see HTTP; either skip HTTP→HTTPS redirects at Nginx and let the CDN do it, or build the target from `$http_x_forwarded_proto` instead of hardcoding `https://`.
- **HSTS** — add `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;` only after HTTPS works for every name and subdomain you redirect to.

## Verify It Works

```bash
# 1. Validate config and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Single hop from HTTP and WWW to HTTPS apex (expect one 301 then 200)
curl -I http://example.com/
curl -I http://www.example.com/path?a=1
curl -I https://www.example.com/

# 3. Follow the chain and count hops
curl -sIL https://www.example.com/ | grep -iE "HTTP/|location:"

# 4. Trailing slash canonicalization
curl -I https://example.com/blog
# expect 301 to https://example.com/blog/

# 5. Query string preserved
curl -I "https://example.com/blog?page=2"
# Location must keep ?page=2

# 6. HSTS only after HTTPS is confirmed
curl -sI https://example.com/ | grep -i strict-transport-security
```

Expected: one `301` to `https://example.com/<same path>` from any variant, query string preserved, no redirect loop.

## Checklist If Something Still Fails

- [ ] **Two hops instead of one** — the HTTP block redirects to `http://example.com` or `https://www.example.com`; make it go straight to `https://example.com$request_uri`.
- [ ] **Redirect loop** — a rule sends `/foo/` → `/foo` while another sends `/foo` → `/foo/`; keep only one policy per path and use exact-match `location =`.
- [ ] **Query string lost** — the target uses `$uri` or a hardcoded path; use `$request_uri` or `$is_args$args`.
- [ ] **POST became GET after redirect** — `301` does that by design; use `308` if the method must be preserved.
- [ ] **HTTPS www fails TLS** — certificate lacks a SAN for `www.example.com`; reissue with both names.
- [ ] **Infinite loop from a global trailing-slash `if`** — replace it with exact-match `location =` rules or remove it and rely on `try_files $uri $uri/` for directories.
- [ ] **CDN redirects `http://` again or causes a loop** — the CDN terminates TLS and forwards HTTP to origin; either do not redirect at Nginx or build the redirect target from `$http_x_forwarded_proto`.
- [ ] **Redirect applies to unknown hosts** — missing a `default_server` block that returns `444` or redirects to the canonical host.
- [ ] **Too many redirects with HSTS** — HSTS is enabled before HTTPS works for all names; fix HTTPS first, then add HSTS.
- [ ] **Subdomains accidentally redirected** — a wildcard `*.example.com` server block was created by mistake; canonicalization should only cover the two names you intend.