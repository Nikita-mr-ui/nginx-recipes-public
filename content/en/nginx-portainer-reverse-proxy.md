---

slug: nginx-portainer-reverse-proxy

title: "Portainer Behind Nginx: HTTPS Reverse Proxy with WebSocket Console and Large Stacks"

problem: "Portainer works through Nginx until you open the container console (WebSocket fails) or upload a large stack (413), and sometimes login redirects to port 9000."

tags: ["portainer", "docker", "reverse-proxy", "websocket"]

nginx_version: "1.26 / 1.27+"

updated: "2026-12-29"

---
## What's the Problem



Portainer's UI is a single-page app talking to its API on the same origin. The container console and the live stack editor use WebSocket connections — without `Upgrade`/`Connection` proxying, Nginx returns `400`/`502` and the console never connects. The default `client_max_body_size 1m` breaks stack imports, template uploads, and backup restores with `413`. And because Portainer listens on two ports — `9000` for plain HTTP and `9443` for its built-in HTTPS — proxying to the wrong scheme gives `502` or SSL handshake errors.



## Working Config



```nginx

map $http_upgrade $connection_upgrade {

    default upgrade;

    ''      close;

}



server {

    listen 80;

    server_name portainer.example.com;



    # Stack / template uploads and backup restores

    client_max_body_size 100m;



    location / {

        # Portainer's plain HTTP port (9000).

        # If Portainer's built-in TLS is used, see the 9443 variant below.

        proxy_pass http://127.0.0.1:9000;

        proxy_http_version 1.1;



        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;



        # Container console and live stack editor use WebSocket

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection $connection_upgrade;



        proxy_read_timeout 3600s;

        proxy_send_timeout 3600s;

    }

}

```



## If Portainer Uses Its Built-In HTTPS (9443)



```nginx

location / {

    proxy_pass https://127.0.0.1:9443;

    proxy_http_version 1.1;

    proxy_ssl_verify off;   # self-signed cert inside the Docker network



    proxy_set_header Host $host;

    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header Upgrade $http_upgrade;

    proxy_set_header Connection $connection_upgrade;



    proxy_read_timeout 3600s;

}

```



Pair `https://` in `proxy_pass` with `9443`, and `http://` with `9000` — the scheme and port must match, otherwise Portainer answers with TLS errors or refuses the plain request.



## What to Customize



- **Port and scheme** — `http://127.0.0.1:9000` for the plain HTTP endpoint; `https://127.0.0.1:9443` plus `proxy_ssl_verify off` (or a trusted cert) for the built-in TLS endpoint.

- **Docker networking** — if Nginx is also a container, `127.0.0.1` refers to Nginx itself. Use the Portainer service name and port (`portainer:9000`).

- **`client_max_body_size 100m`** — set above your largest stack file, template, or backup archive.

- **`proxy_read_timeout 3600s`** — keeps long interactive console sessions from being cut at the default 60s.

- **Subpath (`/portainer/`)** — start Portainer with `--base-url /portainer` (e.g. `command: --base-url /portainer` in compose) and proxy `location /portainer/ { proxy_pass http://127.0.0.1:9000; }` without stripping the prefix.

- **TLS** — terminate HTTPS in Nginx, set `X-Forwarded-Proto $scheme`, and keep the `Host` header; otherwise generated links and redirects point at the internal port.



## Verify It Works



```bash

# 1. Validate config and reload Nginx

sudo nginx -t \&\& sudo systemctl reload nginx



# 2. UI: expect 200 (login page) or 302 to /, never 502

curl -I -H "Host: portainer.example.com" http://127.0.0.1/



# 3. WebSocket handshake: open DevTools -> Network -> WS filter,

#    then open a container console in the UI.

#    The WS request must return 101 Switching Protocols instead of 400/502.

```



## Checklist If Portainer Still Fails Through Nginx



- [ ] `502 Bad Gateway` — wrong port or scheme: Portainer on `9000` is plain HTTP, `9443` is HTTPS. `proxy_pass` must match; for self-signed 9443 add `proxy_ssl_verify off;`.

- [ ] Console shows "unable to connect" and DevTools shows WS `400` — `Upgrade`/`Connection` headers missing, or the `map` block is inside `server` instead of `http`.

- [ ] Stack import, template upload, or backup restore returns `413` — `client_max_body_size` is still at its 1 MB default.

- [ ] Login redirects to `:9000` or the wrong host — `Host` header not forwarded (`proxy_set_header Host $host;`) or Portainer opened via a stale bookmark on the internal port.

- [ ] Blank page under a subpath — Portainer was not started with `--base-url`; the SPA still requests assets from `/`.

- [ ] Nginx and Portainer in separate Docker networks — `127.0.0.1` points to Nginx's own container; use the Portainer service name.

- [ ] Console disconnects after idle — default `proxy_read_timeout` is 60s; raise it in the Portainer location.

- [ ] Links or redirects point to `http://` behind TLS — `X-Forwarded-Proto $scheme` missing.

