# 01 — FastAPI: Introduction & Why FastAPI

## What is FastAPI?

FastAPI is a modern, **high-performance** Python web framework for building APIs, based on:
- **Starlette** — ASGI web framework (async support)
- **Pydantic v2** — data validation via Python type hints
- **OpenAPI** — automatic interactive docs

> FastAPI is one of the fastest Python frameworks — comparable to NodeJS and Go.

---

## Why FastAPI?

| Feature | Flask | Django REST | FastAPI |
|---------|-------|-------------|---------|
| Async support | Limited | Limited | Native |
| Auto docs | No | No | Yes (Swagger + ReDoc) |
| Type safety | No | No | Yes (Pydantic) |
| Performance | Medium | Medium | High |
| Data validation | Manual | Serializers | Automatic |
| Learning curve | Low | High | Medium |
| Modern Python | No | Partial | Yes (3.10+) |

---

## First App

```python
# main.py
from fastapi import FastAPI

app = FastAPI(
    title="My API",
    description="A production-ready FastAPI application",
    version="1.0.0",
)

@app.get("/")
def root():
    return {"message": "Hello World"}

@app.get("/health")
def health():
    return {"status": "ok"}
```

```bash
# Run
uvicorn main:app --reload

# Access:
# App:     http://127.0.0.1:8000
# Swagger: http://127.0.0.1:8000/docs
# ReDoc:   http://127.0.0.1:8000/redoc
# OpenAPI: http://127.0.0.1:8000/openapi.json
```

---

## Project Structure (Production)

```
myapi/
├── app/
│   ├── __init__.py
│   ├── main.py              # App factory, startup/shutdown
│   ├── config.py            # Settings (pydantic-settings)
│   ├── database.py          # DB engine, session
│   │
│   ├── models/              # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── post.py
│   │
│   ├── schemas/             # Pydantic schemas (request/response)
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── post.py
│   │
│   ├── routers/             # Route handlers
│   │   ├── __init__.py
│   │   ├── users.py
│   │   └── posts.py
│   │
│   ├── services/            # Business logic
│   │   ├── user_service.py
│   │   └── post_service.py
│   │
│   ├── repositories/        # DB queries
│   │   ├── user_repo.py
│   │   └── post_repo.py
│   │
│   └── dependencies/        # Reusable DI components
│       ├── auth.py
│       └── db.py
│
├── alembic/                 # Database migrations
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│
├── tests/
│   ├── conftest.py
│   ├── test_users.py
│   └── test_posts.py
│
├── alembic.ini
├── requirements.txt
├── .env
└── docker-compose.yml
```

---

## App Factory Pattern (main.py)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.routers import users, posts, auth
from app.database import engine
from app.config import settings


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("Starting up...")
    yield
    # Shutdown
    print("Shutting down...")


def create_app() -> FastAPI:
    app = FastAPI(
        title=settings.APP_NAME,
        version=settings.APP_VERSION,
        lifespan=lifespan,
        docs_url="/docs" if settings.DEBUG else None,  # Hide docs in prod
    )

    # Middleware
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.ALLOWED_ORIGINS,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    # Routers
    app.include_router(auth.router, prefix="/api/v1/auth", tags=["auth"])
    app.include_router(users.router, prefix="/api/v1/users", tags=["users"])
    app.include_router(posts.router, prefix="/api/v1/posts", tags=["posts"])

    return app


app = create_app()
```

---

## Configuration (pydantic-settings)

```python
# app/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict
from functools import lru_cache


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    APP_NAME: str = "MyAPI"
    APP_VERSION: str = "1.0.0"
    DEBUG: bool = False

    DATABASE_URL: str
    TEST_DATABASE_URL: str = ""

    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    ALLOWED_ORIGINS: list[str] = ["http://localhost:3000"]

    REDIS_URL: str = "redis://localhost:6379"


@lru_cache
def get_settings() -> Settings:
    return Settings()


settings = get_settings()
```

```bash
# .env
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/mydb
SECRET_KEY=your-super-secret-key-here
DEBUG=true
ALLOWED_ORIGINS=["http://localhost:3000","https://myapp.com"]
```

---

## ASGI vs WSGI

| | WSGI (Flask/Django) | ASGI (FastAPI) |
|-|---------------------|----------------|
| Concurrency | Threads/processes | Async/await |
| WebSockets | No | Yes |
| HTTP/2 | No | Yes |
| Performance | Limited | High |
| Python feature | Sync | Async |

FastAPI uses **Uvicorn** (ASGI server) with Gunicorn for production:
```bash
# Dev
uvicorn app.main:app --reload --port 8000

# Production
gunicorn app.main:app \
  -w 4 \
  -k uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000
```

---

## Next Steps
→ `02_ROUTING.md` — Path operations, parameters, and request handling
