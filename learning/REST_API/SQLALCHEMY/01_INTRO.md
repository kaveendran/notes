# 01 — SQLAlchemy 2.0: Core Concepts & Setup

## What is SQLAlchemy?

SQLAlchemy is Python's most powerful ORM (Object-Relational Mapper). Version 2.0 brought a completely redesigned API with native async support.

```
Python Objects ←──────────────→ Database Tables
   User(id=1)   SQLAlchemy ORM    users row (id=1)
   Post(id=5)                     posts row (id=5)
```

---

## Two Layers

| Layer | Purpose | When to Use |
|-------|---------|-------------|
| **Core** | SQL expression language | Complex queries, raw SQL control |
| **ORM** | Object-relational mapping | Most application code |

---

## Installation

```bash
# PostgreSQL (production)
pip install sqlalchemy asyncpg psycopg2-binary

# SQLite (dev/testing)
pip install sqlalchemy aiosqlite
```

---

## Engine & Session Setup

```python
# app/database.py
from sqlalchemy.ext.asyncio import (
    create_async_engine,
    AsyncSession,
    async_sessionmaker,
)
from sqlalchemy.orm import DeclarativeBase
from app.config import settings


# Engine — manages connection pool
engine = create_async_engine(
    settings.DATABASE_URL,
    # postgresql+asyncpg://user:pass@localhost:5432/mydb

    echo=settings.DEBUG,         # Log all SQL
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,
    pool_recycle=3600,
)


# Session factory — creates sessions
AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,      # Keep objects accessible after commit
    autoflush=True,              # Auto-flush before queries
    autocommit=False,
)


# Base class for all models
class Base(DeclarativeBase):
    pass


# Table metadata (auto-create all tables — dev only, use Alembic in prod)
async def create_tables():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


async def drop_tables():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
```

---

## Session Lifecycle

```python
# Per-request session (FastAPI dependency)
from contextlib import asynccontextmanager
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise


# Manual session (scripts, one-off tasks)
async def main():
    async with AsyncSessionLocal() as session:
        async with session.begin():
            # All operations in a transaction
            user = User(name="Alice", email="alice@example.com")
            session.add(user)
        # Auto-commit at end of `begin()` context
```

---

## Core SQL Expression Language

```python
from sqlalchemy import text, select, insert, update, delete

async with AsyncSessionLocal() as session:
    # Raw SQL (use sparingly)
    result = await session.execute(text("SELECT version()"))
    print(result.scalar())

    # Parameterized raw SQL
    result = await session.execute(
        text("SELECT * FROM users WHERE email = :email"),
        {"email": "alice@example.com"}
    )
    user = result.fetchone()

    # ORM select (preferred)
    result = await session.execute(select(User).where(User.email == "alice@example.com"))
    user = result.scalar_one_or_none()
```

---

## SQLAlchemy 1.x vs 2.0

```python
# OLD (1.x) — still works but deprecated
session.query(User).filter(User.id == 1).first()

# NEW (2.0) — use select() + execute()
result = await session.execute(select(User).where(User.id == 1))
user = result.scalar_one_or_none()
```

---

## Next Steps
→ `02_MODELS.md` — Defining models with mapped_column
