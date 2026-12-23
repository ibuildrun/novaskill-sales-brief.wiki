# Архитектура и деплой

| Компонент | Где | Что делает |
| --- | --- | --- |
| Лендинг | `landing/`, https://iloyou.ibuildrun.ru | Статический HTML/CSS/JS без зависимостей и трекеров; 7 блоков, 4 интерактива |
| Зеркало | GitHub Pages, https://ibuildrun.github.io/novaskill-sales-brief/ | Тот же `landing/`, публикуется Actions |
| Telegram-бот | `bot/`, PM2 на хостинге | Long polling grammy, очередь, retry, HTML-ответы, кнопки, баннер |
| Хранилище | Google Apps Script + Google Таблица | `append` / `state` в лист «Задача 2», `LockService`, секрет в теле запроса |
| CI/CD | `.github/workflows/ci.yml` | Тесты — деплой на хостинг — GitHub Pages |
| Книга Excel | `deliverables/NOVASKILL-sales-brief.xlsx` | Локальная копия трёх листов Google Таблицы |

## Поток данных

1. Лендинг статичен: все цифры и формулы лежат в `landing/app.js` и `landing/index.html`.
2. Пользователь пишет боту email. grammy получает update, обработчик вытаскивает адреса.
3. Бот отправляет `POST` в Apps Script: `{secret, action: "append", entries:[…]}`.
4. Apps Script проверяет секрет, блокирует лист, считает следующий номер, пишет строку в «Задачу 2».
5. Бот отвечает подтверждением с номером строки и кнопками. `/last` читает `state` и показывает последние записи.

Google Таблица: https://docs.google.com/spreadsheets/d/1ANsBMw6eBpSw-4CU2Puqb_T38Us7estESXGGpm_yFHg/edit
Листы: «Задание №1» (вывод, ссылки, ответы, время и инструменты), «Расчёты» (исходные данные и формулы), «Задача 2» (база email).

## CI/CD

Файл: [`.github/workflows/ci.yml`](https://github.com/ibuildrun/novaskill-sales-brief/blob/main/.github/workflows/ci.yml)

- **Тесты и проверки** (на каждый push/PR): `npm ci`, 184 unit-теста бота, 146 проверок данных, установка Chromium, 16 e2e-сценариев (1440 и 360).
- **Деплой на хостинг** (push в `main`): rsync `landing/` в webroot, rsync `bot/`, запись `.env` из GitHub Secrets, `npm ci --omit=dev`, `pm2 startOrReload`, `pm2 save`, `node src/check-sheets.js`, smoke-check лендинга. Каталог `cases/` исключён из `--delete`.
- **GitHub Pages** (push в `main`): artifact из `landing/`, `actions/deploy-pages`.

GitHub Secrets (значения не в репозитории): `SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`, `LANDING_PATH`, `BOT_PATH`, `TELEGRAM_BOT_TOKEN`, `GOOGLE_APPS_SCRIPT_URL`, `GOOGLE_APPS_SCRIPT_SECRET`.

## Хостинг

- RSA shared hosting (ispmanager), сайт `iloyou.ibuildrun.ru`: Let's Encrypt, HTTPS, PHP 8.4 FastCGI.
- Webroot: каталог сайта на хостинге; сборка Pages — только статика.
- Бот: отдельный каталог вне webroot, `.env` с правами 600, PM2 `novaskill-bot` под Node 24.
- Деплой идёт по SSH-ключу из GitHub Secret; паролей в репозитории нет.
- Страница кейсов со скринкастами: https://iloyou.ibuildrun.ru/cases/ (вне CI-артефакта, исключена из rsync --delete).

## Локальный запуск

```bash
npm install
npm run serve        # http://127.0.0.1:4173
npm test             # 146 проверок данных + 184 unit-теста бота
npm run test:e2e     # 16 сценариев; нужен Chromium
npm run build:xlsx   # книга Excel из scripts/build-xlsx.py (нужен openpyxl)
cd bot && npm run demo -- "мария@example.com"
```

Требования: Node.js 22+ (проверено на 24 и 26), Python 3 для `npm run serve` и `openpyxl` для книги.

## Решения и ограничения

- Никаких внешних библиотек на лендинге: шрифты локальные (OFL), данных извне нет.
- Backend лендингу не нужен; запись email — единственная операция записи во всём проекте.
- Один экземпляр бота: очередь номеров в процессе; номера в таблице считает Apps Script под `LockService`.
- `cases/` и скринкасты не входят в репозиторий; при необходимости сохраняются на хостинге.
