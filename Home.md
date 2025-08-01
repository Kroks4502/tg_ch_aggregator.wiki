# Telegram Channel Aggregator

## Overview

Telegram Channel Aggregator is a Python-based tool for building custom news feeds from Telegram channels. It forwards or rewrites messages into categorized feeds, filters out unwanted content, and can notify admins about specific message patterns or volumes

## Project Structure

```
tg_ch_aggregator/
├── src/
│   ├── alerts/             # rules & utilities for alerting
│   ├── common/             # shared utilities (links, text, callbacks, etc.)
│   ├── plugins/
│   │   ├── bot/            # bot-side menus, handlers, validators
│   │   └── user/           # user-side monitoring, cleanup, utilities
│   ├── scheduler/          # APScheduler jobs for maintenance tasks​
│   ├── pyrogram_fork/      # custom extensions to Pyrogram (edit media, send groups)
│   └── utils/              # helper modules (custom filters, menu framework)
│   ├── main.py             # entry point; runs scheduler and composes clients​
│   ├── db.py               # PostgreSQL connection via Peewee & gevent integration​
│   ├── clients.py          # initializes user & bot Pyrogram clients
│   ├── settings.py         # environment variables & logging config
├── migrations/             # SQL migration scripts managed by yoyo
├── docker/                 # Dockerfiles and compose configurations
├── tests/                  # pytest suite with async support
└── create_tg_sessions.py   # script for initial session creation and verification​
```

## Technology Stack

- **Programming Language:** Python 3.10+
- **Telegram API client:** PyroFork (Pyrogram fork) for asynchronous interactions
- **Database:** PostgreSQL with Peewee ORM and JSON/Binary JSON support
- **Scheduling:** APScheduler for periodic tasks
- **Asynchronous runtime:** gevent integration for non-blocking DB access
- **Migrations:** yoyo-migrations for schema management
- **Supporting Libraries:** TgCrypto, async\_lru, python-dotenv, psycopg2-binary
- **Development Tools:** black, pre-commit, flake8, pytest, pytest-asyncio

## Runtime Flow

- `main.py` configures logging, connects to the database, optionally launches scheduled jobs, and composes bot and user clients into a unified event loop
- `clients.py` defines two Pyrogram clients: a **user client** for monitoring source channels and a **bot client** for user interactions and control menus
- `scheduler/run.py` initializes an asynchronous scheduler that periodically updates users and channels, processes unread messages, and evaluates alert rules
- Alerts, filters, and message processing logic reside in their respective submodules within `src/alerts`, `src/plugins`, and `src/common`.

## Testing

The project uses pytest with asynchronous support (`pytest-asyncio`) and standard logging configuration for debug output during tests. Test modules mirror the plugin structure and leverage fixtures for consistent setups

---

This wiki page serves as a concise starting point; refer to the repository’s [README](https://github.com/Kroks4502/tg_ch_aggregator/blob/main/README.md) and source files for deeper implementation details.