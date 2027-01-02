---
slug: basic-auth-protect-location
title: "Базовая HTTP-авторизация в Nginx: защита location через auth_basic"
problem: "Нужно закрыть паролем админку, staging или отдельный location, а после правки htpasswd Nginx продолжает пускать со старым паролем."
tags: ["auth", "basic-auth", "htpasswd", "security"]
nginx_version: "1.26 / 1.27+"
updated: "2026-12-28"
---

## В чём проблема

`auth_basic` в Nginx проверяет заголовок `Authorization: Basic ...` по файлу, созданному через `htpasswd` или `openssl passwd`. Типичные грабли:

- **Файл `htpasswd` лежит внутри docroot** и его можно скачать по HTTP — пароли в открытом виде (base64) и хеши утекают.
- **Файл создан через `openssl passwd` без префикса алгоритма** — Nginx не понимает такой формат и отдаёт `401` на любой пароль.
- **Правка `htpasswd` без `reload`** — Nginx читает файл один раз при загрузке воркера, старые учётки продолжают работать.
- **`auth_basic` не сбрасывается в `location`** — при наследовании от `server` закрывается весь сайт целиком, включая статику и health-check.
- **`401` вместо `403`** на неавторизованный запрос — пользователь видит диалог браузера, хотя ожидался просто отказ.

## Рабочий конфиг

```nginx
# /etc/nginx/conf.d/admin.example.com.conf

server {
    listen 80;
    server_name admin.example.com;
    root /var/www/admin;

    # Публичная часть — health-check и статика без пароля
    location = /healthz {
        auth_basic off;
        access_log off;
        return 200 "ok\n";
    }

    # Закрываем админку: всё, что не /healthz, требует пароль
    location / {
        auth_basic           "Admin area";
        auth_basic_user_file /etc/nginx/.htpasswd_admin;

        # Дополнительный слой: пускаем только из офисной подсети
        # allow 10.0.0.0/8;
        # deny  all;

        try_files $uri $uri/ /index.html;
    }

    # Админ-API — отдельный realm и отдельный файл паролей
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

Создание файла паролей (вариант с `htpasswd`, рекомендованный):

```bash
# Первый пользователь (создаёт файл с bcrypt)
sudo htpasswd -cB /etc/nginx/.htpasswd_admin alice

# Последующие пользователи (без -c, иначе перезапишется файл)
sudo htpasswd -B /etc/nginx/.htpasswd_admin bob

# Права: владелец — root, группа — nginx, чтобы воркеры могли читать
sudo chown root:nginx /etc/nginx/.htpasswd_admin
sudo chmod 640 /etc/nginx/.htpasswd_admin

# Обязательный reload после правки файла
sudo nginx -t && sudo systemctl reload nginx
```

Если `htpasswd` нет (минимальный образ), можно через `openssl`:

```bash
# Важно: префикс -apr1 или -6 в начале строки — без него Nginx не распознает хеш
printf 'alice:%s\n' "$(openssl passwd -apr1 'S3cureP@ss')" | sudo tee /etc/nginx/.htpasswd_admin >/dev/null
```

Почему именно так:

- **`htpasswd -B`** создаёт bcrypt (`$2y$...`) — устойчив к брутфорсу, в отличие от `MD5`/`apr1`.
- **Файл вне docroot** (`/etc/nginx/.htpasswd_admin`, а не `/var/www/...`) — его нельзя скачать по HTTP, даже если забыли правило в конфиге.
- **`auth_basic off;` в `location = /healthz`** — сбрасывает наследование от `server`, иначе health-check начнёт отдавать `401` и балансировщик снимет узел из пула.
- **Отдельные `auth_basic_user_file`** для разных `location` — пользователи API не пересекаются с пользователями админки.
- **Права `root:nginx` / `640`** — воркер читает файл, но посторонние пользователи системы — нет.

## Что менять под себя

- **`server_name`** и **`root`** — подставьте свой домен и docroot.
- **`auth_basic_user_file`** — абсолютный путь к файлу; относительный считается от `prefix` (обычно `/etc/nginx/`), лучше всегда указывать полный.
- **Realm-строка** (`"Admin area"`) — показывается в диалоге браузера; для API-клиентов не важна, для людей — сделайте понятной.
- **`htpasswd -B` vs `-s`** — `-B` (bcrypt) предпочтителен; `-s` (SHA-1) формально работает, но слабее.
- **`allow`/`deny`** — дополнительный слой защиты по IP; раскомментируйте, если админка доступна только из офиса/VPN.
- **`auth_basic off;`** — ставьте его в каждом публичном `location`, иначе `server`-уровень наследуется и публичная часть закроется.
- **Отдельный `htpasswd` на каждый `location`** — упрощает ротацию: удалили файл — отключили доступ к одному разделу, не трогая остальные.

## Как проверить, что всё работает

```bash
# 1. Проверяем синтаксис и применяем конфиг
sudo nginx -t && sudo systemctl reload nginx

# 2. Без креденшелов должен быть 401 и WWW-Authenticate: Basic realm="..."
curl -i -H "Host: admin.example.com" http://127.0.0.1/

# 3. С правильным паролем должен быть 200 (или 404, если файла нет — но не 401)
curl -i -u alice:S3cureP@ss -H "Host: admin.example.com" http://127.0.0.1/

# 4. С неправильным паролем снова 401
curl -i -u alice:wrong -H "Host: admin.example.com" http://127.0.0.1/

# 5. Публичный health-check должен отвечать 200 без пароля
curl -i -H "Host: admin.example.com" http://127.0.0.1/healthz
```

## Чек-лист, если авторизация не работает

- [ ] Файл `htpasswd` лежит внутри docroot — вынесите в `/etc/nginx/` и проверьте `curl http://.../.htpasswd_admin` (должно быть `403`/`404`).
- [ ] Формат строки — `user:hash` в одной строке, без пробелов вокруг двоеточия, файл заканчивается `\n`.
- [ ] Хеш создан без префикса алгоритма (`openssl passwd` без `-apr1`/`-6`) — Nginx такой файл молча игнорирует и отдаёт `401` на любой пароль.
- [ ] После правки файла не сделан `reload` — Nginx держит содержимое `htpasswd` в памяти воркеров до перезагрузки.
- [ ] Права на файл не дают воркеру его прочитать — в `error.log` будет `open() ".../.htpasswd_admin" failed (13: Permission denied)`, в браузере `401`.
- [ ] `auth_basic` унаследован из `server` и закрывает health-check — добавьте `auth_basic off;` в публичный `location`.
- [ ] `401` приходит на каждый запрос, включая статику — вы забыли про `auth_basic off;` в `location`, который должен быть открыт.
- [ ] API-клиент не передаёт `Authorization` — для `curl` нужен `-u user:pass`, для fetch — `headers: { Authorization: 'Basic ' + btoa(user + ':' + pass) }`.
- [ ] Хотите `403` вместо `401` для неавторизованных — Nginx так не умеет из коробки, нужен `error_page 401 =403 /403.html;` или внешний проксирующий слой.