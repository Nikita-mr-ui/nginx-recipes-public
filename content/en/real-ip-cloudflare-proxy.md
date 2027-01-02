---

slug: real-ip-cloudflare-proxy

title: "Nginx Behind Cloudflare: Real Client IP with set_real_ip_from and CF-Connecting-IP"

problem: "Logs, rate limiting, and allow/deny rules see Cloudflare's edge IP instead of the real client because Nginx only reads the TCP source address."

tags: ["cloudflare", "real-ip", "proxy", "rate-limit"]

nginx_version: "1.26 / 1.27+"

updated: "2026-12-29"

---
## What's the Problem



When traffic goes through Cloudflare, the TCP connection to your origin comes from a Cloudflare edge IP. `$remote_addr` and `$binary_remote_addr` contain that edge IP, so `limit_req_zone`, `allow`/`deny`, geo rules, and application logs treat every visitor as the same handful of Cloudflare addresses. Cloudflare passes the real client IP in the `CF-Connecting-IP` header. Nginx must be told which proxies to trust (`set_real_ip_from`) and which header to read (`real_ip_header CF-Connecting-IP`).



## Working Config



```nginx

http {

    # Cloudflare edge ranges — refresh from https://www.cloudflare.com/ips/

    set_real_ip_from 173.245.48.0/20;

    set_real_ip_from 103.21.244.0/22;

    set_real_ip_from 103.22.200.0/22;

    set_real_ip_from 103.31.4.0/22;

    set_real_ip_from 141.101.64.0/18;

    set_real_ip_from 108.162.192.0/18;

    set_real_ip_from 190.93.240.0/20;

    set_real_ip_from 188.114.96.0/20;

    set_real_ip_from 197.234.240.0/22;

    set_real_ip_from 198.41.128.0/17;

    set_real_ip_from 162.158.0.0/15;

    set_real_ip_from 104.16.0.0/13;

    set_real_ip_from 104.24.0.0/14;

    set_real_ip_from 172.64.0.0/13;

    set_real_ip_from 131.0.72.0/22;



    set_real_ip_from 2400:cb00::/32;

    set_real_ip_from 2606:4700::/32;

    set_real_ip_from 2803:f800::/32;

    set_real_ip_from 2405:b500::/32;

    set_real_ip_from 2405:8100::/32;

    set_real_ip_from 2a06:98c0::/29;

    set_real_ip_from 2c0f:f248::/32;



    # Cloudflare sets this header itself; it cannot be spoofed through the edge

    real_ip_header CF-Connecting-IP;



    # Rate limit keyed by the real client IP, not the Cloudflare edge IP

    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;



    log_format realip '$remote_addr (orig=$realip_remote_addr) - "$request" $status '

                      'cf=$http_cf_connecting_ip';



    server {

        listen 80;

        server_name example.com;



        access_log /var/log/nginx/access.log realip;



        location /api/ {

            limit_req zone=api_limit burst=20 nodelay;

            limit_req_status 429;



            proxy_pass http://127.0.0.1:3000;

            proxy_http_version 1.1;

            proxy_set_header Host $host;

            proxy_set_header X-Real-IP $remote_addr;

            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_set_header X-Forwarded-Proto $scheme;

        }

    }

}

```



## If You Prefer X-Forwarded-For



`CF-Connecting-IP` is simpler and cannot be forged while traffic goes through Cloudflare. If you must use `X-Forwarded-For` (for example, with an additional load balancer in front), enable recursive parsing so Nginx walks the chain from the right and skips trusted proxies:



```nginx

set_real_ip_from 10.0.0.0/8;   # your load balancer, plus the Cloudflare ranges above



real_ip_header X-Forwarded-For;

real_ip_recursive on;

```



Without `real_ip_recursive on`, Nginx takes the leftmost address in `X-Forwarded-For` — which is exactly the value a client can inject before the request reaches Cloudflare.



## Lock Down the Origin



If your origin is reachable directly on its public IP, anyone can send their own `CF-Connecting-IP` header and spoof `$remote_addr` — bypassing rate limits and IP allowlists. Restrict ports 80/443 on the origin firewall to Cloudflare IP ranges (same list), and ideally enable **Authenticated Origin Pulls** (mTLS) in Cloudflare so Nginx only accepts connections coming through Cloudflare.



## What to Customize



- **Cloudflare ranges** — refresh them from `https://www.cloudflare.com/ips/` periodically (the list changes occasionally); keep them in a dedicated `include` file.

- **`real_ip_header`** — stay on `CF-Connecting-IP` unless you have a second proxy hop and configure `real_ip_recursive on`.

- **Multiple proxies** (Cloudflare → your LB → Nginx) — add the LB addresses to `set_real_ip_from` too, otherwise the replacement chain stops at the LB.

- **Applications** — pass `X-Real-IP $remote_addr` / `X-Forwarded-For` from Nginx, or configure the app to trust `CF-Connecting-IP` directly.



## Verify It Works



```bash

# 1. Validate config and reload Nginx

sudo nginx -t \&\& sudo systemctl reload nginx



# 2. Direct request: remote_addr is your real test client, CF-Connecting-IP is absent

curl -H "Host: example.com" http://127.0.0.1/api/



# 3. Simulate a Cloudflare edge (only works if the source IP is trusted):

#    temporarily add `set_real_ip_from 127.0.0.1;`, reload, test, then remove it

curl -H "Host: example.com" -H "CF-Connecting-IP: 203.0.113.10" http://127.0.0.1/api/

tail -n 1 /var/log/nginx/access.log

# expect $remote_addr to show 203.0.113.10 and $realip_remote_addr to show 127.0.0.1

```



## Checklist If Real IP Is Still Wrong



- [ ] `set_real_ip_from` does not cover the source the request actually came from — `$remote_addr` stays the proxy IP. Compare `$remote_addr` and `$realip_remote_addr` in the log.

- [ ] `real_ip_header` uses a header Cloudflare does not set (e.g. `X-Real-IP`) — Cloudflare sets `CF-Connecting-IP`.

- [ ] Using `X-Forwarded-For` without `real_ip_recursive on` — Nginx takes the leftmost, client-spoofable value.

- [ ] Origin is reachable directly — attackers can forge `CF-Connecting-IP`; firewall the origin to Cloudflare ranges and enable Authenticated Origin Pulls.

- [ ] Rate limiting still puts everyone in one bucket — check the zone key is `$binary_remote_addr` (not `$http_x_forwarded_for`) and reload Nginx after the change.

- [ ] Application still logs the proxy IP — Nginx fixed `$remote_addr`, but the app reads headers; pass `X-Real-IP`/`X-Forwarded-For` or teach the app about `CF-Connecting-IP`.

- [ ] `nginx -t` fails on `set_real_ip_from` — CIDR typo, or the directive is placed outside `http`/`server`/`location`.

