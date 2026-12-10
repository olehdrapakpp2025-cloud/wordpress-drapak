# wordpress-drapak

Розрахунково-графічна робота з дисципліни «Операційні системи»
(НУ «Львівська політехніка», кафедра САП, група ПП-21, Драпак Олег).

**Тема:** розгортання WordPress веб-аплікації із використанням Docker Compose
на двох машинах — Ubuntu і Windows — з'єднаних мережею.

## Склад стеку

| Сервіс | Образ | Призначення |
|---|---|---|
| `db-drapak` | `mysql:8.0` | база даних WordPress, дані в іменованому томі `dbdata` |
| `wordpress-drapak` | `wordpress:5.1.1-fpm-alpine` | WordPress на PHP-FPM (порт 9000 усередині мережі), файли в томі `wordpress` |
| `webserver-drapak` | `nginx:1.15.12-alpine` | вебсервер: HTTP 80 → 301 на HTTPS 443, FastCGI до `wordpress-drapak:9000` |

Усі сервіси під'єднані до мережі `app-network` (драйвер `bridge`).
Адреса сайту — `https://oleh-drapak.local` (запис у файлі hosts, самопідписаний сертифікат OpenSSL).

## Структура репозиторію

```
wordpress-drapak/
├── docker-compose.yml
├── .env.example          # шаблон змінних; справжній .env з паролями не публікується
├── .gitignore            # .env і приватний ключ nginx-conf/certs/*.key
├── .dockerignore
├── .gitattributes        # LF у репозиторії (файли редагувалися і в Windows, і в Linux)
└── nginx-conf/
    ├── nginx.conf
    └── certs/
        └── oleh-drapak.crt   # самопідписаний сертифікат (ключ .key лишається локально)
```

## Запуск

1. Додати запис у файл hosts:
   `127.0.0.1 oleh-drapak.local www.oleh-drapak.local`
   (Linux — `/etc/hosts` через `sudo`; Windows — `C:\Windows\System32\drivers\etc\hosts` від імені адміністратора).
2. Згенерувати ключ і сертифікат (новий ключ потребує й нового сертифіката):
   ```bash
   cd nginx-conf/certs
   openssl genrsa -out oleh-drapak.key 2048
   openssl req -new -x509 -key oleh-drapak.key -out oleh-drapak.crt -days 365 \
     -subj "/C=UA/ST=Lviv/L=Lviv/O=LPNU/OU=CAD/CN=oleh-drapak.local" \
     -addext "subjectAltName=DNS:oleh-drapak.local,DNS:www.oleh-drapak.local"
   ```
3. Створити `.env` із шаблону й задати власні паролі (наприклад, `openssl rand -hex 16`):
   `cp .env.example .env`
4. Запустити стек: `docker compose up -d` (Ubuntu) або `docker-compose up -d` (Windows, Docker Desktop).
5. Відкрити `https://oleh-drapak.local`, підтвердити перехід попри самопідписаний сертифікат
   і пройти встановлення WordPress.

Перевірка: `docker compose ps`, `docker compose logs <сервіс>`; зупинка — `docker compose down`.

## Де розгорнуто

| | Ubuntu | Windows |
|---|---|---|
| Машина | віртуальна машина VirtualBox `oleh-node2`, Ubuntu 24.04.5 LTS | фізичний ПК, Windows 11 Enterprise |
| Docker | Docker Engine 29.1.3 (`docker.io`) + Docker Compose 2.40.3 (`docker-compose-v2`) | Docker Desktop 4.102.0 (бекенд WSL 2): Engine 29.10.1, Compose 5.8.1 |
| Адреса в мережі host-only | 192.168.56.21 | 192.168.56.1 |
| `docker compose up -d` разом із завантаженням образів | ≈ 59 с | ≈ 50 с |

Windows-частину виконано на фізичному ПК: VirtualBox на цьому ПК працює поверх Hyper-V
(увімкнено захист VBS), тому вкладена віртуалізація, потрібна Docker Desktop (WSL 2),
у віртуальній машині Windows недоступна.
