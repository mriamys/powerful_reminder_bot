<p align="center">
  <a href="README.md">🇬🇧 English</a> • <b>🇷🇺 Русский</b> • <a href="README.uk.md">🇺🇦 Українська</a>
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

## Обзор

**Powerful Reminder Bot** — персональный менеджер задач и напоминаний в Telegram на базе `aiogram`, `aiosqlite` и `APScheduler`. Каждый пользователь ведёт собственный приватный список разовых и ежедневных задач прямо в чате через удобные клавиатуры.

## Возможности

- **Разовые и ежедневные задачи**:
  - Пошаговое создание через FSM (`➕ Добавить задачу`): название, тип (`📝 Только один раз` или `🔁 Каждый день`) и время напоминания `ЧЧ:ММ` (или без напоминания).
  - Одноразовые задачи автоматически удаляются из базы сразу после отметки о выполнении.
  - Ежедневные задачи сбрасываются в `00:00` (с самовосстанавливающейся проверкой `ensure_daily_reset` при открытии списка и проверке напоминаний, если бот был выключен в полночь).
- **Inline-управление задачами**:
  - Просмотр списка в `📝 Мои задачи`, открытие карточки задачи, переключение статуса выполнения (из карточки или прямо из уведомления-напоминания) и удаление.
- **Надёжная доставка напоминаний**:
  - `AsyncIOScheduler` проверяет задачи каждую минуту в заданном часовом поясе `TIMEZONE` (`zoneinfo`, по умолчанию `Europe/Kyiv`).
  - Дата отправки `last_reminded_date` фиксируется строго после успешной доставки сообщения, поэтому при сбое бот повторяет попытку через минуту; для новых ежедневных задач, время которых сегодня уже прошло, напоминания начинаются со следующего дня.

## Команды и использование

| Команда / Кнопка | Описание |
| --- | --- |
| `/start` | Приветствие и вывод основной клавиатуры (`📝 Мои задачи`, `➕ Добавить задачу`) |
| `/help` | Краткая справка по разовым и ежедневным задачам |
| `📝 Мои задачи` | Список активных задач пользователя с inline-кнопками управления |
| `➕ Добавить задачу` | Запуск сценария добавления задачи (название → периодичность → время `ЧЧ:ММ` или пропуск) |

## Стек технологий

- **Язык**: Python 3.11+
- **Фреймворк бота**: `aiogram` `3.13.1`
- **База данных**: SQLite (`aiosqlite` `0.20.0`, файл `tasks.db`)
- **Планировщик**: `APScheduler` `3.10.4` (`AsyncIOScheduler` + `zoneinfo`)
- **Конфигурация**: `python-dotenv` `1.0.1`
- **Развёртывание**: Docker и Docker Compose

## Установка и запуск

### 1. Настройка переменных окружения

Скопируйте `.env.example` в `.env` и укажите параметры:

```env
BOT_TOKEN=your_bot_token_here
TIMEZONE=Europe/Kyiv
```

- `BOT_TOKEN` — токен Telegram-бота (обязательно)
- `TIMEZONE` — часовой пояс IANA для сброса ежедневных задач и расписания напоминаний (опционально, по умолчанию `Europe/Kyiv`)

### 2. Запуск через Docker Compose

Убедитесь, что внешняя сеть `bots-net` создана (`docker network create bots-net`), затем выполните:

```bash
docker compose up -d --build
```

### 3. Локальный запуск

```bash
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python bot.py
```

## Структура проекта

```text
powerful_reminder_bot/
├── bot.py               # Обработчики aiogram, FSM создания задач и задачи APScheduler
├── db.py                # Асинхронная схема SQLite (aiosqlite) и функции работы с задачами
├── requirements.txt     # Зафиксированные зависимости Python
├── .env.example         # Пример файла переменных окружения
├── Dockerfile           # Образ контейнера (Python 3.11 slim)
├── docker-compose.yml   # Конфигурация Docker Compose
├── LICENSE              # Лицензия Apache 2.0
└── NOTICE               # Уведомление об авторстве
```

## Лицензия и авторство

Проект распространяется под лицензией **Apache License, Version 2.0** — подробности в файлах [LICENSE](LICENSE) и [NOTICE](NOTICE).

- **Оригинальный автор**: [mriamys](https://github.com/mriamys)
- **Оригинальный репозиторий**: [https://github.com/mriamys/powerful_reminder_bot](https://github.com/mriamys/powerful_reminder_bot)

Если проект оказался полезен, вы можете поставить звезду или сделать Fork на GitHub с сохранением уведомлений об авторстве.
