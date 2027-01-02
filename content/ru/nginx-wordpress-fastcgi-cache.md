---
slug: nginx-wordpress-fastcgi-cache
title: "WordPress за Nginx: fastcgi_cache с обходом для /wp-admin/ и авторизованных"
problem: "WordPress работает за Nginx, но каждый запрос уходит в PHP, потому что fastcgi_cache не настроен, либо /wp-admin/ и авторизованные пользователи получают кэш и видят устаревшие страницы."
tags: ["wordpress", "fastcgi_cache", "php-fpm", "cache", "performance"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## В чём проблема

WordPress рендерит каждую страницу через PHP, поэтому без FastCGI-кэша Nginx отправляет каждый запрос в PHP-FPM — медленно под нагрузкой и легко перегружает бэкенд. `fastcgi_cache` это исправляет, но наивная настройка ломает сайт:

- **Кэшируется админка** — `/wp-admin/` и `wp-login.php` никогда не должны отдаваться из кэша; иначе вы видите устаревшие дашборды и сломанные nonce.
- **Авторизованные получают кэш** — WordPress ставит cookie `wordpress_logged_in_*`; без обхода такие пользователи получают анонимный закэшированный HTML.
- **Кэш никогда не срабатывает** — WordPress отправляет `Set-Cookie` и `Cache-Control` почти на всех ответах; Nginx отказывается их кэшировать, если не задан `fastcgi_ignore_headers`.
- **Cache stampede** — множество одновременных запросов к протухшей странице все уходят в PHP; `fastcgi_cache_lock` это предотвращает.
- **Статика тоже идёт через PHP** — без static `location` сайт становится ещё медленнее.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

Директивы `map` и `fastcgi_cache_path` должны находиться в контексте `http` (например, `/etc/nginx/conf.d/wordpress.conf`):

```nginx
# Зона кэша на диске
fastcgi_cache_path /var/cache/nginx/wpcache levels=1:2 keys_zone=wpcache:100m inactive=60m max_size=1g;
fastcgi_cache_key "$scheme$request_method$host$request_uri";

# Обход кэша для админки, логина, REST API и превью
map $request_uri $skip_cache_uri {
    default 0;
    ~*/wp-admin/       1;
    ~*wp-login\.php    1;
    ~*/wp-json/        1;
    ~*preview=true     1;
    ~*nocache          1;
}

# Обход кэша для авторизованных и покупателей
map $http_cookie $skip_cache_cookie {
    default 0;
    ~*wordpress_logged_in       1;
    ~*comment_author            1;
    ~*wp-settings               1;
    ~*woocommerce_items_in_cart 1;
    ~*woocommerce_cart_hash     1;
    ~*wordpress_no_cache        1;
}

server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/wordpress;
    index index.php index.html;
    charset utf-8;

    client_max_body_size 64m;

    # Статика отдаётся напрямую, никогда через PHP
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|webp|woff|woff2|ttf|eot)$ {
        expires 30d;
        access_log off;
        try_files $uri =404;
    }

    location = /favicon.ico { log_not_found off; access_log off; }
    location = /robots.txt  { allow all; log_not_found off; access_log off; }

    # Никогда не разрешаем исполнение PHP в uploads
    location ~* /(?:uploads|files)/.*\.php$ {
        deny all;
    }

    # Защищаем чувствительные файлы
    location = /wp-config.php { deny all; }
    location = /xmlrpc.php   { deny all; }

    # Фронт-контроллер WordPress
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP-FPM с FastCGI-кэшем
    location ~ \.php$ {
        try_files $uri =404;

        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;
        fastcgi_param PATH_INFO       $fastcgi_path_info;

        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;

        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        fastcgi_busy_buffers_size 64k;

        fastcgi_read_timeout 60s;
        fastcgi_send_timeout 60s;
        fastcgi_connect_timeout 60s;

        # FastCGI-кэш
        fastcgi_cache wpcache;
        fastcgi_cache_valid 200 301 302 1h;
        fastcgi_cache_methods GET HEAD;
        fastcgi_cache_bypass $skip_cache_uri $skip_cache_cookie;
        fastcgi_no_cache  $skip_cache_uri $skip_cache_cookie;
        fastcgi_cache_use_stale error timeout updating http_500 http_503;
        fastcgi_cache_lock on;
        fastcgi_cache_background_update on;
        fastcgi_cache_revalidate on;

        # Критично: игнорируем заголовки WordPress, которые отключают кэш
        fastcgi_ignore_headers Cache-Control Expires Set-Cookie;

        fastcgi_hide_header X-Powered-By;

        # Отладочный заголовок: HIT / MISS / BYPASS / EXPIRED / STALE
        add_header X-FastCGI-Cache $upstream_cache_status always;
    }
}
```

## Что менять под себя

- **`fastcgi_cache_path`** — директория, размер зоны (`100m`), `inactive` (60m) и `max_size` (1g). Создайте директорию и дайте веб-пользователю права на запись: `sudo mkdir -p /var/cache/nginx/wpcache && sudo chown www-data:www-data /var/cache/nginx/wpcache`.
- **`fastcgi_cache_key`** — включает схему, метод, хост и полный URI, поэтому разные query string получают отдельные записи кэша.
- **`$skip_cache_uri` / `$skip_cache_cookie`** — дополняйте map'ы cookie'ами ваших плагинов (WooCommerce, membership и т.д.). Каждая cookie, делающая страницу персональной, должна быть в `$skip_cache_cookie`.
- **`fastcgi_ignore_headers`** — оставляйте `Set-Cookie`, `Cache-Control` и `Expires` игнорируемыми; без этого WordPress мешает кэшированию. Обход по map'ам заменяет защиту, которую обычно даёт `Set-Cookie`.
- **`fastcgi_cache_valid`** — 1h — безопасный дефолт; уменьшите для часто обновляемых сайтов.
- **`fastcgi_cache_bypass` / `fastcgi_no_cache`** — оба должны использовать одни и те же переменные, чтобы обойдённые запросы не сохранялись в кэш.
- **`fastcgi_pass`** — должен совпадать с сокетом/портом вашего пула PHP-FPM (`php8.3-fpm.sock` или `127.0.0.1:9000`).
- **`$realpath_root`** — используйте при деплое WordPress через симлинки; иначе подойдёт `$document_root`.
- **`add_header X-FastCGI-Cache`** — помните, что `add_header` внутри `location` сбрасывает унаследованные заголовки из `server`/`http`; если добавляете security headers в `server`, продублируйте их здесь.

## Проверка

```bash
# 1. Создаём директорию кэша
sudo mkdir -p /var/cache/nginx/wpcache
sudo chown www-data:www-data /var/cache/nginx/wpcache

# 2. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 3. Первый запрос должен быть MISS, второй — HIT
curl -I https://example.com/ | grep -i X-FastCGI-Cache
curl -I https://example.com/ | grep -i X-FastCGI-Cache

# 4. Админка и логин должны обходить кэш
curl -I https://example.com/wp-admin/ | grep -i X-FastCGI-Cache
curl -I https://example.com/wp-login.php | grep -i X-FastCGI-Cache

# 5. Cookie авторизованного пользователя должна обходить кэш
curl -I -H "Cookie: wordpress_logged_in_test=1" https://example.com/ | grep -i X-FastCGI-Cache

# 6. В uploads PHP исполняться не должен
curl -I https://example.com/wp-content/uploads/shell.php
```

Ожидаемо: `MISS`, затем `HIT` для главной; `BYPASS` для `/wp-admin/`, `wp-login.php` и cookie авторизации; `403` для PHP в uploads.

## Чек-лист, если что-то всё ещё не работает

- [ ] **`X-FastCGI-Cache` всегда `MISS`** — директория `fastcgi_cache_path` отсутствует/нет прав или `fastcgi_cache` не задан в PHP-локации.
- [ ] **`X-FastCGI-Cache` всегда `BYPASS`** — `$skip_cache_uri` или `$skip_cache_cookie` совпадает с каждым запросом; проверьте regex в map (например, слишком широкий `~*wp-`).
- [ ] **Админка показывает устаревшие страницы** — `/wp-admin/` нет в `$skip_cache_uri` или отсутствует `fastcgi_cache_bypass`.
- [ ] **Авторизованные видят закэшированный HTML** — `wordpress_logged_in` нет в `$skip_cache_cookie` или отсутствует `fastcgi_no_cache`.
- [ ] **Кэш не срабатывает на обычных страницах** — в `fastcgi_ignore_headers` нет `Set-Cookie`/`Cache-Control`, поэтому заголовки WordPress отключают кэш.
- [ ] **502 Bad Gateway** — несовпадение пути/порта сокета PHP-FPM или PHP-FPM не запущен.
- [ ] **`unknown "skip_cache_uri" variable` на `nginx -t`** — `map` размещён внутри `server`; он должен быть в `http`.
- [ ] **Ошибка `fastcgi_cache_path` при reload** — директория не существует или воркер не может в неё писать.
- [ ] **Nonce или формы ломаются у авторизованных** — они попадают в кэш; убедитесь, что обход по cookie активен и `fastcgi_no_cache` использует те же map'ы.
- [ ] **Статика всё ещё идёт через PHP** — отсутствует блок `location ~* \.(css|js|...)` или он стоит после PHP-локации с конфликтующим regex.