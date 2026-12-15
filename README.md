# perkd

**perkd** — открытая (AGPL-3.0) персональная информационная система.

- **Один пользователь = один VPS = один аккаунт Claude.** Данные принадлежат вам и живут на вашем сервере.
- Каждая сфера жизни — отдельный **модуль**: свой сервис, свой публичный репозиторий, своя база SQLite. Внутри сферы — инструменты `<что>-tracker`.
- Модули:
  - [**price-tracker**](https://github.com/sermel-llm/price-tracker) — отслеживание цен (позже войдёт в сферу `finance`);
  - [**health**](https://github.com/sermel-llm/health) — здоровье: `lab-tracker` (анализы), дальше `visit-tracker`, `pill-tracker` и другие.

Этот репозиторий — общая инфраструктура: обратный прокси Caddy с автоматическим HTTPS для поддоменов всех модулей и общая Docker-сеть `web`. Позже здесь появятся общий вход, стартовая страница и установщик.

Правила, которым следует каждый модуль: [docs/module-contract.md](docs/module-contract.md). Новый модуль начинается с ТЗ по шаблону [docs/module-spec-template.md](docs/module-spec-template.md). Интерфейс — по [docs/design-process.md](docs/design-process.md).

## Установка на VPS

1. Установите Docker и плагин Compose (см. docs.docker.com).
2. Откройте только нужные порты:
   ```bash
   sudo ufw allow 22/tcp
   sudo ufw allow 80/tcp
   sudo ufw allow 443
   sudo ufw enable
   ```
3. В DNS создайте A-записи для поддоменов модулей (например, `prices.example.com`) на IP сервера.
4. Склонируйте репозиторий и заполните настройки:
   ```bash
   git clone <url-репозитория-perkd> && cd perkd
   cp .env.example .env
   nano .env   # ACME_EMAIL и домены модулей
   ```
5. Запустите Caddy:
   ```bash
   docker compose up -d
   ```
6. Установите каждый модуль по инструкции из его репозитория (обычно `cp .env.example .env && docker compose up -d`). Caddy сам получит сертификаты.

Подробная инструкция с нуля — подготовка сервера, SSH, DNS, секреты и проверка — в [price-tracker/docs/install.md](https://github.com/sermel-llm/price-tracker/blob/main/docs/install.md).

## Как добавить модуль

1. Добавьте переменную домена в `.env.example` и `.env`, например `NOTES_DOMAIN=notes.example.com`.
2. Добавьте блок в `Caddyfile`:
   ```caddy
   {$NOTES_DOMAIN} {
   	import common
   	reverse_proxy notes:8000
   }
   ```
3. В `docker-compose.yml` модуля подключите контейнер к сети `web`:
   ```yaml
   services:
     notes:
       container_name: notes
       networks: [web]
   networks:
     web:
       external: true
   ```
4. Создайте A-запись DNS и пересоздайте Caddy: `docker compose up -d` (не `restart`: он не перечитывает `.env`).

## Лицензия

[GNU AGPL-3.0](LICENSE)
