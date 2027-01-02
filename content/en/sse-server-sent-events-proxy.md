---

slug: sse-server-sent-events-proxy

title: "Nginx + SSE (Server-Sent Events): Stream Events Without Buffering"

problem: "EventSource connects, but events arrive all at once when the stream ends or the connection drops after 60 seconds, because Nginx buffers the upstream response."

tags: ["sse", "streaming", "proxy_buffering", "eventsource"]

nginx_version: "1.26 / 1.27+"

updated: "2026-12-29"

---
## What's the Problem



SSE is a long-lived HTTP response with `Content-Type: text/event-stream`. By default, Nginx reads the upstream response into its proxy buffers before forwarding it to the client (`proxy_buffering on`) and closes idle proxied connections after `proxy_read_timeout` (60 seconds). Gzip in Nginx buffers output too. The result: events arrive delayed or batched when the stream ends, or the connection silently dies mid-stream. The fix is to disable response buffering and caching in that location, raise read/send timeouts, disable gzip there, and optionally let the backend send `X-Accel-Buffering: no`.



## Working Config



```nginx

server {

    listen 80;

    server_name example.com;



    location /events/ {

        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;



        proxy_set_header Host $host;

        proxy_set_header Connection "";

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;



        # Deliver chunks to the client immediately

        proxy_buffering off;

        proxy_cache off;

        chunked_transfer_encoding on;



        # Keep the long-lived connection open between events

        proxy_read_timeout 3600s;

        proxy_send_timeout 3600s;



        # gzip holds chunks in its own buffer — turn it off for SSE

        gzip off;

    }

}

```



## Backend-Controlled Alternative



Nginx recognizes the `X-Accel-Buffering: no` response header and skips buffering for that specific response, even if the location keeps defaults. Useful when only some endpoints stream:



```js

// Express example

res.setHeader('Content-Type', 'text/event-stream');

res.setHeader('Cache-Control', 'no-cache');

res.setHeader('Connection', 'keep-alive');

res.setHeader('X-Accel-Buffering', 'no'); // tells Nginx not to buffer this response

res.flushHeaders();

```



A location-level `proxy_buffering off;` is still more predictable — the header is a per-response override, not a replacement.



## What to Customize



- **`location /events/`** — your SSE route; keep the same prefix that the frontend `new EventSource(...)` uses.

- **Timeouts** — `3600s` is a sane default for chat/notifications; increase if events are rarer. The timer resets every time a chunk is sent, so a long stream with heartbeats never times out.

- **`Connection ""`** — clears the header so HTTP/1.1 keepalive to the upstream works; without it Nginx sends `Connection: close` on upgraded hops.

- **Cloudflare / CDN in front** — send a comment heartbeat (e.g. `: ping\\n\\n`) every 15–30 seconds and keep `Cache-Control: no-cache`; idle SSE streams behind a CDN may be closed.

- **gzip** — if `gzip on` lives in `http {}` with a broad `gzip_types`, exclude `text/event-stream` or override with `gzip off;` in this location.



## Verify It Works



```bash

# 1. Validate config and reload Nginx

sudo nginx -t \&\& sudo systemctl reload nginx



# 2. Watch events arrive live (-N disables curl's own buffering)

curl -N -H "Host: example.com" -H "Accept: text/event-stream" http://127.0.0.1/events/



# 3. Response headers: text/event-stream, no Content-Length, chunked transfer

curl -s -D - -o /dev/null --max-time 3 -H "Host: example.com" http://127.0.0.1/events/ | grep -i -E "content-type|transfer-encoding|content-length"

```



## Checklist If Events Are Still Batched or Drop



- [ ] Events arrive only when the stream closes — `proxy_buffering off` is missing, inherited `proxy_buffering on` from `http`, or gzip is compressing `text/event-stream`.

- [ ] Connection dies after \~60 seconds — default `proxy_read_timeout`; raise it in the SSE location.

- [ ] Backend flushes (`res.flush()`) but the client still gets batches — a CDN or load balancer in front is buffering; configure it as well.

- [ ] Backend sends `X-Accel-Buffering: no` but it is ignored — `proxy_ignore_headers` includes `X-Accel-Buffering` (remove it), or the response is not proxied through Nginx at all.

- [ ] `gzip on` globally with `gzip_types *` or `text/event-stream` listed — add `gzip off;` to the SSE location or remove the type.

- [ ] Browser `EventSource` keeps reconnecting — the response must keep `Content-Type: text/event-stream` and the backend should send `retry:` or heartbeat comments; an immediate close triggers reconnect loops.

- [ ] Behind Cloudflare — add heartbeat comments every 15–30s and `Cache-Control: no-cache`; also make sure Rocket Loader/transform features don't touch the stream endpoint.

