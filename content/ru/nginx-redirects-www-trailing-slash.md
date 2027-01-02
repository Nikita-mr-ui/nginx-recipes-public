---
slug: nginx-redirects-www-trailing-slash
title: "Редиректы Nginx: www на apex, HTTP на HTTPS и слеш на конце без циклов"
problem: "Сайт доступен и как http://www.example.com, и как https://example.com — это даёт дубли в поиске, цепочки редиректов или циклы, если правила www, HTTPS и слеша на конце собраны наивно."
tags: ["redirects", "301", "www", "https", "trailing-slash", "seo"]
nginx_version: "1.26 / 1.27+"
updated: "2027-01-02"
---

## В чём проблема

Браузеры и поисковики считают `http://www.example.com/path`, `https://example.com/path` и `https://example.com/path/` разными URL. Канонизация должна сводить все варианты к одному адресу **одним 301**. Частые ошибки:

- **Цепочки редиректов** — `http://www.example.com/x` → `http://example.com/x` → `https://example.com/x` → `https://example.com/x/` — три хопа. Каждый хоп добавляет задержку и тратит краулинговый бюджет.
- **Неверная цель `return`** — правило отправляет `/foo/` на `/foo`, а другое — `/foo` на `/foo/`, получается бесконечный цикл.
- **301 на POST** — `301` заставляет браузер повторить запрос как `GET`. Если метод нужно сохранить, используйте `308`.
- **В сертификате нет SAN** — HTTPS-запрос на `www` падает на TLS ещё до редиректа, если сертификат не покрывает `www.example.com`.
- **Теряется query string** — при использовании `$uri` вместо `$request_uri` (или `$is_args$args`) пропадает `?a=1`.
- **Глобальное правило слеша через широкий `if`** — совпадает с `/` или уже со слешем и вызывает циклы.

## Рабочий конфиг (Nginx 1.26 / 1.27+)

Сертификат должен покрывать оба имени, например `certbot -d example.com -d www.example.com`.

```nginx
# 1. HTTP: оба имени → HTTPS apex за один хоп
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    server_tokens off;

    # $request_uri сохраняет полный путь и query string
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

# 3. Канонический apex-сервер (отдаёт контент)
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

    # Принудительный слеш для маршрута, который НЕ является реальным каталогом
    # (проксируемые/SPA-пути; для реальных каталогов try_files $uri $uri/ сработает сам)
    location = /blog {
        return 301 /blog/$is_args$args;
    }

    # Обратный вариант: убрать слеш у точного пути
    # location = /about/ {
    #     return 301 /about$is_args$args;
    # }
}
```

Замечания по слешу на конце:

- С `try_files $uri $uri/` Nginx **автоматически** редиректит `/dir` на `/dir/`, если `dir` — реальный каталог на диске. Явное правило для статических каталогов не нужно.
- Для проксируемых и SPA-маршрутов (где `$uri/` не существует на диске) используйте точное совпадение `location =` для каждого пути, который нужно канонизировать, как показано на `/blog`.
- Не ставьте глобальный `if ($request_uri ~ ^(.+)/+$) { return 301 ...; }`, если не протестировали его — он может зацепить лишние пути и создать циклы.

Опционально: отклонять неизвестные Host вместо отдачи канонического сайта:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 444;
}
```

## Что менять под себя

- **Канонический хост** — этот конфиг делает `example.com` (apex) каноническим и редиректит `www` на него. Чтобы выбрать `www`, поменяйте местами два HTTPS-блока и поправьте цель в HTTP-блоке на `https://www.example.com$request_uri`.
- **SAN сертификата** — должен включать и `example.com`, и `www.example.com`; иначе HTTPS `www` падает на TLS до редиректа.
- **`$request_uri` vs `$is_args$args`** — `$request_uri` сохраняет путь и query string одним токеном; используйте `$is_args$args`, когда собираете *новый* путь вроде `/blog/`.
- **301 vs 308** — `301` для GET/SEO-канонизации; `308`, когда нужно сохранить метод (POST/PUT).
- **Политика слеша** — выберите один стиль. Для каталогов `try_files $uri $uri/` уже обрабатывает `/dir` → `/dir/`. Для проксируемых маршрутов — точечные `location =`.
- **За CDN / балансировщиком, который терминирует TLS** — Nginx может видеть HTTP; либо не делайте HTTP→HTTPS редирект в Nginx и отдайте его CDN, либо стройте цель из `$http_x_forwarded_proto` вместо жёсткого `https://`.
- **HSTS** — добавляйте `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;` только после того, как HTTPS работает для всех имён и поддоменов, куда ведёте редирект.

## Проверка

```bash
# 1. Проверяем конфиг и перезагружаем Nginx
sudo nginx -t && sudo systemctl reload nginx

# 2. Один хоп с HTTP и WWW на HTTPS apex (ожидаем один 301, затем 200)
curl -I http://example.com/
curl -I http://www.example.com/path?a=1
curl -I https://www.example.com/

# 3. Идём по цепочке и считаем хопы
curl -sIL https://www.example.com/ | grep -iE "HTTP/|location:"

# 4. Канонизация слеша на конце
curl -I https://example.com/blog
# ожидаем 301 на https://example.com/blog/

# 5. Query string сохраняется
curl -I "https://example.com/blog?page=2"
# Location должен сохранить ?page=2

# 6. HSTS — только после проверки HTTPS
curl -sI https://example.com/ | grep -i strict-transport-security
```

Ожидаемо: один `301` на `https://example.com/<тот же путь>` из любого варианта, query string сохранена, цикла нет.

## Чек-лист, если что-то всё ещё не работает

- [ ] **Два хопа вместо одного** — HTTP-блок редиректит на `http://example.com` или `https://www.example.com`; направьте сразу на `https://example.com$request_uri`.
- [ ] **Цикл редиректов** — одно правило шлёт `/foo/` → `/foo`, другое — `/foo` → `/foo/`; оставьте одну политику на путь и используйте точное `location =`.
- [ ] **Теряется query string** — цель использует `$uri` или жёсткий путь; применяйте `$request_uri` или `$is_args$args`.
- [ ] **POST стал GET после редиректа** — это поведение `301`; используйте `308`, если метод нужно сохранить.
- [ ] **HTTPS www падает на TLS** — в сертификате нет SAN для `www.example.com`; перевыпустите с обоими именами.
- [ ] **Бесконечный цикл из-за глобального `if` для слеша** — замените на точечные `location =` или уберите правило и полагайтесь на `try_files $uri $uri/` для каталогов.
- [ ] **CDN снова редиректит `http://` или вызывает цикл** — CDN терминирует TLS и шлёт в origin HTTP; либо не редиректь в Nginx, либо строить цель из `$http_x_forwarded_proto`.
- [ ] **Редирект применяется к неизвестным хостам** — нет `default_server`-блока, который возвращает `444` или редиректит на канонический хост.
- [ ] **Слишком много редиректов при HSTS** — HSTS включён до того, как HTTPS заработал на всех именах; сначала почините HTTPS, потом включайте HSTS.
- [ ] **Случайно редиректятся поддомены** — по ошибке создан wildcard `*.example.com`; канонизация должна покрывать только два нужных имени.