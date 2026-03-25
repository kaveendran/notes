# 02 — Alembic: Setup & Configuration

## Installation

```bash
pip install alembic
```

---

## Initialize Alembic

```bash
alembic init alembic
```

Creates:
```
alembic/
├── env.py              # Migration environment config
├── script.py.mako      # Template for new migrations
└── versions/           # Migration files go here (empty initially)
alembic.ini             # Main config file
```

---

## Configure `alembic.ini`

```ini
# alembic.ini
[alembic]
# Path to migration scripts
script_location = alembic

# (optional) if you use env vars, leave this blank and set in env.py
sqlalchemy.url = postgresql://user:pass@localhost/mydb

# File naming
file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(rev)s_%%(slug)s

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

---

## Configure `alembic/env.py` (Critical!)

This is the most important file. It connects Alembic to your app's models.

```python
# alembic/env.py
import asyncio
import os
from logging.config import fileConfig

from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config

from alembic import context

# Import your models so Alembic can see them
from app.database import Base
from app.models import user, post, order   # Import ALL model modules!
# The imports above register models with Base.metadata

# Load .env file
from dotenv import load_dotenv
load_dotenv()

# Alembic config
config = context.config

# Logging
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# Target metadata — Alembic uses this to detect schema changes
target_metadata = Base.metadata

# Use DATABASE_URL from environment (overrides alembic.ini)
def get_url():
    return os.environ.get("DATABASE_URL", config.get_main_option("sqlalchemy.url"))


def run_migrations_offline() -> None:
    """Run migrations without DB connection (generates SQL script)."""
    url = get_url()
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,          # Detect column type changes
        compare_server_default=True, # Detect server default changes
    )
    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        compare_type=True,
        compare_server_default=True,
        include_schemas=True,
    )
    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    """Run migrations with async engine."""
    configuration = config.get_section(config.config_ini_section, {})
    configuration["sqlalchemy.url"] = get_url()

    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,   # No pooling for migrations
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


def run_migrations_online() -> None:
    """Run migrations with live DB connection."""
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

---

## Project Structure

```
myapi/
├── app/
│   ├── database.py      ← Base class
│   ├── models/
│   │   ├── __init__.py  ← Import all models here!
│   │   ├── user.py
│   │   └── post.py
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/        ← Migration files live here
├── alembic.ini
└── .env
```

```python
# app/models/__init__.py — IMPORTANT: import all models
from app.models.user import User        # noqa: F401
from app.models.post import Post        # noqa: F401
from app.models.order import Order      # noqa: F401
# All models must be imported so Base.metadata knows about them
```

---

## Verify Setup

```bash
# Check current state
alembic current

# Show migration history
alembic history

# Check what Alembic would auto-generate (dry run)
alembic check
```

---

## Next Steps
→ `03_MIGRATIONS.md` — Creating and running migrations
