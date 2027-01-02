---
slug: nginx-php-fpm-laravel-symfony
title: "Nginx + PHP-FPM для Laravel и Symfony: фронт-контроллер, безопасность и исправление 502"
problem: "Laravel или Symfony возвращают 404 на всех маршрутах кроме главной, отдают .env или исполняют другие PHP-файлы, либо периодически возвращают 502 из-за расхождения Nginx и PHP-FPM по сокету или пути фронт-контроллера."
tags: ["php", "php-fpm", "laravel", "symfony", "fastcgi", "502", "404"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-01"
---

## В чём проблема

Laravel и Symfony используют паттерн **фронт-контроллера**: каждый запрос, который не является существующим статическим файлом, должен уходить в `public/index.php`, а любой другой `.php`-файл исполняться не должен. Частые поломки за Nginx:

- **404 на всех маршрутах кроме `/`** — нет `try_files` или fallback указывает не туда; Nginx отдаёт только физически существующие файлы.
- **`.env` или `composer.json` скачиваются** — `root` указывает на корень проекта, а не на `public/`.
- **Другие `.php`-файлы исполняются** — «свободный» `location ~ \.php$` без защиты позволяет PHP-FPM запустить произвольный скрипт.
- **502 Bad Gateway** — неверный `fastcgi_pass` (сокет/порт), PHP-FPM не запущен, права на сокет, или `SCRIPT_FILENAME` указывает на симлинк, который PHP-FPM не может разрешить.
- **`Primary script unknown` в логе PHP-FPM** — `SCRIPT_FILENAME` собран из `$document_root`, а не из `$realpath_root`, когда проект развёрнут через симлинки.

Фреймворки отличаются одной строкой: fallback в `try_files` у Laravel — `/index.php?$query_string`, у Symfony — `/index.php$is_args$args`.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

### Laravel

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    server_tokens off;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    root /var/www/app/public;
    index index.php;

    charset utf-8;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Фронт-контроллер Laravel
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # Исполняться может только фронт-контроллер
    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;

        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;

        fastcgi_hide_header X-Powered-By;
        internal;
    }

    # Блокируем все остальные .php
    location ~ \.php$ {
        return 404;
    }

    # Блокируем dotfiles (.env, .git, .htaccess), но оставляем ACME
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

### Symfony

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    root /var/www/project/public;
    index index.php;

    location / {
        # Фронт-контроллер Symfony
        try_files $uri /index.php$is_args$args;
    }

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;

        internal;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

В обоих случаях пул PHP-FPM должен слушать тот же сокет/порт:

```ini
; /etc/php/8.3/fpm/pool.d/www.conf
[www]
user = www-data
group = www-data
listen = /var/run/php/php8.3-fpm.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660
```

## Что менять под себя

- **`root`** — всегда каталог `public/`, никогда не корень проекта. Оба фреймворка отдают `index.php` из `public/`.
- **Fallback в `try_files`** — Laravel: `/index.php?$query_string`; Symfony: `/index.php$is_args$args`. Вариант Symfony также работает для Laravel, но `?$query_string` — документированная форма Laravel.
- **`fastcgi_pass`** — путь к сокету (`unix:/var/run/php/php8.3-fpm.sock`) или TCP (`127.0.0.1:9000`). Должен совпадать с `listen` в пуле PHP-FPM и версией PHP.
- **`$realpath_root`** — используйте для `SCRIPT_FILENAME`, если приложение развёрнуто через симлинки (Capistrano, Envoyer, Deployer). При обычном root достаточно `$document_root`.
- **`internal`** в локации фронт-контроллера — запрещает прямой внешний доступ к `/index.php/...`, но сохраняет внутренний редирект из `try_files`.
- **`location ~ \.php$ { return 404; }`** — обязательна. Без неё любой `.php`-файл внутри `public/` становится исполняемым.
- **`location ~ /\.(?!well-known).*`** — блокирует `.env`, `.git`, `.htaccess`, но сохраняет работу проверки Let's Encrypt.
- **`fastcgi_hide_header X-Powered-By`** — убирает заголовок с версией PHP; опционально, но рекомендуется.
- **Docker** — если Nginx и PHP-FPM в разных контейнерах, Unix-сокет в контейнере Nginx отсутствует; используйте `fastcgi_pass php:9000;` и общую сеть.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Фронт-контроллер: маршрут без физического файла должен вернуть 200, а не 404
curl -I https://app.example.com/login
curl -I https://app.example.com/api/health

# 3. .env и composer.json не должны скачиваться
curl -I https://app.example.com/.env
curl -I https://app.example.com/composer.json

# 4. Произвольные PHP-файлы должны возвращать 404
curl -I https://app.example.com/index.php
curl -I https://app.example.com/phpinfo.php

# 5. Связность PHP-FPM: в логах нет "connect() failed" и "Primary script unknown"
sudo journalctl -u php8.3-fpm --since "5 min ago" | tail -n 20
sudo tail -n 20 /var/log/nginx/error.log

# 6. Сокет существует и принадлежит веб-пользователю
ls -l /var/run/php/php8.3-fpm.sock
```

## Чек-лист, если что-то всё ещё не работает

- [ ] **404 на всех маршрутах кроме `/`** — нет fallback в `try_files` или он указывает на несуществующий файл; Laravel нужен `/index.php?$query_string`, Symfony — `/index.php$is_args$args`.
- [ ] **502 Bad Gateway** — `fastcgi_pass` указывает на сокет/порт, который PHP-FPM не слушает, или PHP-FPM не запущен (`systemctl status php8.3-fpm`).
- [ ] **502 с `Permission denied` на сокете** — владелец/группа/режим сокета в пуле FPM должны совпадать с пользователем воркера Nginx (обычно `www-data`).
- [ ] **`Primary script unknown` в логе PHP-FPM** — `SCRIPT_FILENAME` использует `$document_root` при симлинковом root; переключитесь на `$realpath_root`.
- [ ] **`.env` скачивается** — `root` указывает на корень проекта вместо `public/`, или отсутствует блок для dotfiles.
- [ ] **Любой `.php`-файл исполняется** — отсутствует защита `location ~ \.php$ { return 404; }` или regex фронт-контроллера слишком широкий.
- [ ] **Docker: 502, а сокета в контейнере Nginx нет** — Unix-сокеты не разделяются между контейнерами; используйте `fastcgi_pass php:9000;`.
- [ ] **404 на статике в `/build` или `/bundles`** — нет отдельной `location` с `try_files $uri =404;`; документация Symfony рекомендует её для каталогов ассетов.