---
slug: nginx-certbot-ssl-https-setup-renewal
title: "Nginx Certbot SSL/HTTPS: Working Config, Renewal Hook and Common Errors"
problem: "HTTPS does not work or the certificate silently expires because Nginx is misconfigured, the certificate chain is incomplete, or Nginx is never reloaded after Certbot renewal."
tags: ["ssl", "https", "certbot", "letsencrypt", "tls", "renewal"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## What's the Problem

After running `certbot --nginx` or configuring SSL manually, you hit one of these:

- **Browser shows `NET::ERR_CERT_AUTHORITY_INVALID`** — the server sends only the leaf certificate, not the intermediate chain (common when `ssl_certificate` points to `cert.pem` instead of `fullchain.pem`).
- **Certificate expired even though Certbot says "renewed"** — Nginx reloaded before the new files were written, or was never reloaded at all after renewal.
- **`SSL_do_handshake() failed` in `error.log`** — certificate path mismatch, missing private key, or protocol/cipher mismatch.
- **Certbot validation fails (`Timeout during authorization`)** — port 80 is closed in the firewall, so Let's Encrypt cannot fetch `/.well-known/acme-challenge/`.

The root cause in most cases is not Certbot itself, but Nginx configuration: wrong certificate file, missing chain, or a renewal hook that does not reload Nginx.

## Working Config

```nginx
# /etc/nginx/conf.d/example.com.conf

server {
    listen 80;
    listen [::]:80;
    server_name example.com;

    # Certbot HTTP-01 validation path MUST be reachable over plain HTTP
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        default_type "text/plain";
    }

    # Everything else: permanent redirect to HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;                              # Nginx 1.25.1+ syntax
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # Do NOT uncomment if ssl_protocols / ssl_session_cache are set above (causes duplicate directive error)
    # include /etc/letsencrypt/options-ssl-nginx.conf;
    # ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

Key points:

- **`fullchain.pem`**, not `cert.pem` — this file contains your certificate plus the intermediate CA, so clients can build the trust chain.
- **`listen 80` must stay open** — Certbot's HTTP-01 challenge needs port 80 even after HTTPS is enabled. Closing it is the most common reason certificates expire silently.
- **`http2 on;`** as a standalone directive is the correct syntax for Nginx 1.25.1+; `listen 443 ssl http2;` is deprecated.
- **`location ^~ /.well-known/acme-challenge/`** must come before the redirect, otherwise Certbot cannot validate the domain.

### Automatic renewal with a proper reload hook

Certbot's systemd timer or cron job runs `certbot renew` automatically. The critical part is reloading Nginx **only after** a successful renewal, so Nginx never picks up stale files:

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
/usr/bin/systemctl reload nginx
```

```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Alternatively, put the hook in `/etc/letsencrypt/cli.ini`:

```ini
deploy_hook = systemctl reload nginx
```

> **`systemctl reload nginx`** is preferred over `restart`: reload re-reads the new certificate files without dropping active connections. If you issued the certificate with `certbot --nginx` (not `certonly --webroot`), Certbot already configures the reload hook automatically.

## What to Customize

- **Domain names** — replace `example.com` in `server_name`, `ssl_certificate`, and `ssl_certificate_key` paths. The directory name under `/etc/letsencrypt/live/` must match the certificate name exactly.
- **Webroot path** — set `root` inside the `acme-challenge` location to the directory Certbot uses. If you ran `certbot --nginx`, Certbot edits this automatically; for manual config, use `/var/www/html` or your actual docroot.
- **TLS protocols** — for a public site, `TLSv1.2 TLSv1.3` is the safe default. For internal APIs where you control all clients, `TLSv1.3` alone is acceptable.
- **HTTP→HTTPS redirect** — the `return 301` block is standard. If you need HSTS, add `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;` inside the 443 server block, but only after confirming HTTPS works on all subdomains.

## Verify It Works

```bash
# 1. Validate syntax and reload Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Confirm HTTPS is served over HTTP/2 with no certificate warnings
curl -I --http2 https://example.com

# 3. Verify the full certificate chain (must end with "Verify return code: 0 (ok)")
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | grep -E "s:|i:|Verify return code"

# 4. Confirm HTTP redirects to HTTPS with 301
curl -I http://example.com

# 5. Confirm Certbot validation path is NOT redirected (expect 404, NOT 301)
curl -I http://example.com/.well-known/acme-challenge/test

# 6. Verify renewal hook and run a dry-run renewal
ls -l /etc/letsencrypt/renewal-hooks/deploy/
sudo certbot renew --dry-run
```

## Checklist If It Still Fails

- [ ] Confirm the certificate exists and matches the path — run `sudo certbot certificates` and check `/var/log/letsencrypt/letsencrypt.log` if missing.
- [ ] Use `fullchain.pem`, not `cert.pem` — `cert.pem` contains only the leaf certificate and breaks chain verification in browsers and `curl`.
- [ ] Check that the directory name under `/etc/letsencrypt/live/` matches your certificate name — a mismatch causes `PEM_read_bio_X509_AUX()` errors on reload.
- [ ] Port `80` is open in every firewall — closing port `80` after enabling HTTPS is the #1 cause of silent certificate expiration.
- [ ] The `acme-challenge` location is placed before `return 301` — getting a `301` on `/.well-known/acme-challenge/` breaks renewal.
- [ ] Nginx reloads after every renewal — use `--deploy-hook "systemctl reload nginx"` or a script in `renewal-hooks/deploy/`.
- [ ] Inspect `error.log` for `SSL_do_handshake() failed` or `certificate verify failed` — indicates a cert/key mismatch, missing chain, or protocol mismatch.
- [ ] Check that the private key matches the certificate — compare `openssl x509 -noout -modulus -in /etc/letsencrypt/live/example.com/fullchain.pem | openssl md5` and `openssl rsa -noout -modulus -in /etc/letsencrypt/live/example.com/privkey.pem | openssl md5` (hashes must be identical).
- [ ] Run `sudo nginx -t` after any edit — a syntax error prevents new certificates from loading.