<p align="center">
  <a href="README.md">🇬🇧 English</a> • <a href="README.ru.md">🇷🇺 Русский</a> • <b>🇺🇦 Українська</b>
</p>

# Powerful Reminder Bot

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/aiogram-3.13.1-2CA5E0?logo=telegram&logoColor=white" alt="aiogram 3.13.1">
  <img src="https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white" alt="SQLite aiosqlite">
  <img src="https://img.shields.io/badge/APScheduler-3.10.4-orange" alt="APScheduler">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0"></a>
</p>

## Огляд

**Powerful Reminder Bot** — персональний менеджер завдань і нагадувань у Telegram на базі `aiogram`, `aiosqlite` та `APScheduler`. Кожен користувач веде власний приватний список разових і щоденних завдань безпосередньо в чаті за допомогою зручних клавіатур.

## Можливості

- **Разові та щоденні завдання**:
  - Покрокове створення через FSM (`➕ Добавить задачу`): назва, тип (`📝 Только один раз` або `🔁 Каждый день`) і час нагадування `ГГ:ХХ` (або без нагадування).
  - Одноразові завдання автоматично видаляються з бази одразу після відмітки про виконання.
  - Щоденні завдання скидаються о `00:00` (із самовідновлюваною перевіркою `ensure_daily_reset` під час відкриття списку та перевірки нагадувань, якщо бот був вимкнений опівночі).
- **Inline-керування завданнями**:
  - Перегляд списку в `📝 Мои задачи`, відкриття картки завдання, перемикання статусу виконання (із картки або прямо зі сповіщення-нагадування) та видалення.
- **Надійна доставка нагадувань**:
  - `AsyncIOScheduler` перевіряє завдання щохвилини в заданому часовому поясі `TIMEZONE` (`zoneinfo`, типово `Europe/Kyiv`).
  - Дата надсилання `last_reminded_date` фіксується суворо після успішної доставки повідомлення, тож у разі збою бот повторює спробу через хвилину; для нових щоденних завдань, час яких сьогодні вже минув, нагадування починаються з наступного дня.

## Команди та використання

| Команда / Кнопка | Опис |
| --- | --- |
| `/start` | Привітання та виведення основної клавіатури (`📝 Мои задачи`, `➕ Добавить задачу`) |
| `/help` | Коротка довідка щодо разових і щоденних завдань |
| `📝 Мои задачи` | Список активних завдань користувача з inline-кнопками керування |
| `➕ Добавить задачу` | Запуск сценарію додавання завдання (назва → періодичність → час `ГГ:ХХ` або пропуск) |

## Стек технологій

- **Мова**: Python 3.11+
- **Фреймворк бота**: `aiogram` `3.13.1`
- **База даних**: SQLite (`aiosqlite` `0.20.0`, файл `tasks.db`)
- **Планувальник**: `APScheduler` `3.10.4` (`AsyncIOScheduler` + `zoneinfo`)
- **Конфігурація**: `python-dotenv` `1.0.1`
- **Розгортання**: Docker і Docker Compose

## Встановлення та запуск

### 1. Налаштування змінних середовища

Скопіюйте `.env.example` у `.env` та вкажіть параметри:

```env
BOT_TOKEN=your_bot_token_here
TIMEZONE=Europe/Kyiv
```

- `BOT_TOKEN` — токен Telegram-бота (обов'язково)
- `TIMEZONE` — часовий пояс IANA для скидання щоденних завдань і розкладу нагадувань (опційно, типово `Europe/Kyiv`)

### 2. Запуск через Docker Compose

Переконайтеся, що зовнішня мережа `bots-net` створена (`docker network create bots-net`), потім виконайте:

```bash
docker compose up -d --build
```

### 3. Локальний запуск

```bash
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python bot.py
```

## Структура проєкту

```text
powerful_reminder_bot/
├── bot.py               # Обробники aiogram, FSM створення завдань і завдання APScheduler
├── db.py                # Асинхронна схема SQLite (aiosqlite) та функції роботи із завданнями
├── requirements.txt     # Зафіксовані залежності Python
├── .env.example         # Приклад файлу змінних середовища
├── Dockerfile           # Образ контейнера (Python 3.11 slim)
├── docker-compose.yml   # Конфігурація Docker Compose
├── LICENSE              # Ліцензія Apache 2.0
└── NOTICE               # Повідомлення про авторство
```

## Ліцензія та авторство

Проєкт поширюється за ліцензією **Apache License, Version 2.0** — подробиці у файлах [LICENSE](LICENSE) та [NOTICE](NOTICE).

- **Оригінальний автор**: [mriamys](https://github.com/mriamys)
- **Оригінальний репозиторій**: [https://github.com/mriamys/powerful_reminder_bot](https://github.com/mriamys/powerful_reminder_bot)

Якщо проєкт став у пригоді, ви можете поставити зірку або зробити Fork на GitHub зі збереженням повідомлень про авторство.
