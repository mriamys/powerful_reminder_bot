<p align="center">
  <b>🇬🇧 English</b> • <a href="README.ru.md">🇷🇺 Русский</a> • <a href="README.uk.md">🇺🇦 Українська</a>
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

## Overview

**Powerful Reminder Bot** is a personal Telegram task manager and reminder bot built with `aiogram`, `aiosqlite`, and `APScheduler`. Every user manages their own private list of one-time and daily recurring tasks right inside Telegram using reply and inline keyboards.

## Features

- **One-Time & Daily Recurring Tasks**:
  - Guided FSM task creation (`➕ Добавить задачу`): enter a title, pick `📝 Только один раз` (one-time) or `🔁 Каждый день` (daily), and set a `HH:MM` reminder time or skip it.
  - One-time tasks are automatically removed from the database as soon as they are marked completed.
  - Daily tasks reset to undone at `00:00` (with a self-healing `ensure_daily_reset` check on every list open and scheduler tick in case the bot was offline at midnight).
- **Inline Task Management**:
  - View all personal tasks under `📝 Мои задачи`, inspect task cards, toggle completion status (either in the task card or directly on reminder notifications), and delete tasks.
- **Reliable Reminder Delivery**:
  - `AsyncIOScheduler` checks reminders every minute in the configured `TIMEZONE` (`zoneinfo`, defaulting to `Europe/Kyiv`).
  - Records `last_reminded_date` only after `bot.send_message` succeeds, automatically retrying on transient network/API errors; for newly added daily tasks whose reminder time already passed today, reminders start the next day.

## Commands & Usage

| Command / Button | Description |
| --- | --- |
| `/start` | Greet the user and display the main reply keyboard (`📝 Мои задачи`, `➕ Добавить задачу`) |
| `/help` | Show quick usage instructions for one-time and daily tasks |
| `📝 Мои задачи` | List all active tasks for the current user with inline buttons to inspect/toggle/delete |
| `➕ Добавить задачу` | Start the interactive task creation flow (title → frequency → `HH:MM` reminder or skip) |

## Tech Stack

- **Language**: Python 3.11+
- **Bot Framework**: `aiogram` `3.13.1`
- **Database**: SQLite (`aiosqlite` `0.20.0`, stored in `tasks.db`)
- **Scheduler**: `APScheduler` `3.10.4` (`AsyncIOScheduler` + `zoneinfo`)
- **Configuration**: `python-dotenv` `1.0.1`
- **Deployment**: Docker & Docker Compose

## Setup & Deployment

### 1. Configure Environment Variables

Copy `.env.example` to `.env` and set your values:

```env
BOT_TOKEN=your_bot_token_here
TIMEZONE=Europe/Kyiv
```

- `BOT_TOKEN` — Telegram bot token (required)
- `TIMEZONE` — IANA timezone name for daily resets and reminder schedules (optional, default `Europe/Kyiv`)

### 2. Run with Docker Compose

Ensure the external `bots-net` Docker network exists (`docker network create bots-net`), then run:

```bash
docker compose up -d --build
```

### 3. Run Locally

```bash
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python bot.py
```

## Project Structure

```text
powerful_reminder_bot/
├── bot.py               # aiogram bot handlers, FSM task creation, and APScheduler jobs
├── db.py                # Async SQLite (aiosqlite) schema and task CRUD helpers
├── requirements.txt     # Pinned Python dependencies
├── .env.example         # Example environment configuration
├── Dockerfile           # Container definition (Python 3.11 slim)
├── docker-compose.yml   # Docker Compose service configuration
├── LICENSE              # Apache License 2.0
└── NOTICE               # Attribution notice
```

## License & Attribution

This project is licensed under the **Apache License, Version 2.0** — see the [LICENSE](LICENSE) and [NOTICE](NOTICE) files for details.

- **Original Author**: [mriamys](https://github.com/mriamys)
- **Original Repository**: [https://github.com/mriamys/powerful_reminder_bot](https://github.com/mriamys/powerful_reminder_bot)

If you find this project useful, feel free to star or fork the repository on GitHub while keeping the attribution notices intact.
