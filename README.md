<div align="center">

# ☕ MacCoffee Bot

**Старый Telegram-бот для шуточной статистики по МакКофе**<br />
**A legacy Telegram bot for playful MacCoffee stats**

<br />

[![Русский](https://img.shields.io/badge/Язык-Русский-6750A4?style=for-the-badge&logo=googletranslate&logoColor=white)](#-русская-версия)
[![English](https://img.shields.io/badge/Language-English-386A20?style=for-the-badge&logo=googletranslate&logoColor=white)](#-english-version)
[![Python](https://img.shields.io/badge/Python-3.10%2B-1C1B1F?style=for-the-badge&logo=python&logoColor=3776AB)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-0061A4?style=for-the-badge)](LICENSE)

</div>

> ⚠️ **Старый бот, оставленный здесь как архив.**<br />
> ⚠️ **An old bot, kept here as an archive.**

---

## 🇷🇺 Русская версия

Небольшой Telegram-бот для шуточного учёта выпитого МакКофе. Бот случайным образом начисляет объём напитка, иногда «проливает» его и ведёт личную статистику пользователей.

### ☕ Возможности

| Команда | Что делает |
| :--- | :--- |
| `/start` | Приветствие и клавиатура с основными действиями |
| `/maccoffee` | Случайно начисляет от 0,1 до 6 литров МакКофе |
| `/stats` | Показывает личный итог и топ-5 пользователей |

Также бот реагирует на точные фразы `Випити маккофе`, `Выпить маккофе` и `маккофе`. Между начислениями действует часовой cooldown; шанс «пролить» напиток — 15%.

Данные пользователей и статистика хранятся в локальной SQLite-базе `maccoffee.db`. Файл базы создаётся автоматически при запуске и не включается в репозиторий.

### ⚡ Запуск

Нужен Python 3.10 или новее.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export BOT_TOKEN="токен_от_BotFather"
python coffee.py
```

Для Windows PowerShell переменную можно задать командой `$env:BOT_TOKEN="токен_от_BotFather"`.

Не добавляй токен в исходный код или Git. Бот читает его из переменной окружения `BOT_TOKEN`.

---

## 🇬🇧 English version

A small Telegram bot for playfully tracking how much MacCoffee users have “drunk.” It randomly adds drink amounts, sometimes “spills” coffee, and keeps per-user stats.

### ☕ Features

| Command | Description |
| :--- | :--- |
| `/start` | Shows a welcome message and the main reply keyboard |
| `/maccoffee` | Randomly adds between 0.1 and 6 liters of MacCoffee |
| `/stats` | Shows your total and the top-five leaderboard |

The bot also responds to the exact phrases `Випити маккофе`, `Выпить маккофе`, and `маккофе`. There is a one-hour cooldown between entries and a 15% chance of a coffee “spill.”

User stats are stored in the local SQLite database `maccoffee.db`. The database is created automatically at runtime and is excluded from the repository.

### ⚡ Run

Python 3.10 or newer is required.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export BOT_TOKEN="your_BotFather_token"
python coffee.py
```

On Windows PowerShell, set the variable with `$env:BOT_TOKEN="your_BotFather_token"`.

Keep the bot token out of source code and Git. The bot reads it from the `BOT_TOKEN` environment variable.

---

## 📄 License

MIT — see [`LICENSE`](LICENSE).
