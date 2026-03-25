# Project 01 — Todo API (Foundations)

## Goal
Build a full CRUD Todo API from scratch — the "Hello World" of backend development. Master the full stack: FastAPI + SQLAlchemy + Alembic + Auth + Tests.

## What You'll Practice
- Project setup and structure
- SQLAlchemy models + Alembic migrations
- Full CRUD endpoints
- JWT authentication
- Input validation with Pydantic
- Error handling
- Tests with pytest

---

## Project Structure
```
todo-api/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── todo.py
│   ├── schemas/
│   │   ├── user.py
│   │   └── todo.py
│   ├── routers/
│   │   ├── auth.py
│   │   ├── users.py
│   │   └── todos.py
│   ├── repositories/
│   │   ├── user_repo.py
│   │   └── todo_repo.py
│   ├── dependencies/
│   │   ├── auth.py
│   │   └── db.py
│   └── security.py
├── alembic/
│   ├── env.py
│   └── versions/
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_todos.py
├── alembic.ini
├── requirements.txt
└── .env
```

---

## Models

```python
# app/models/todo.py
from sqlalchemy import String, Boolean, Text, ForeignKey, Enum as SAEnum
from sqlalchemy.orm import Mapped, mapped_column, relationship
from datetime import datetime
from enum import Enum
from app.database import Base, TimestampMixin


class Priority(str, Enum):
    low = "low"
    medium = "medium"
    high = "high"
    urgent = "urgent"


class Todo(TimestampMixin, Base):
    __tablename__ = "todos"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200), nullable=False)
    description: Mapped[str | None] = mapped_column(Text)
    completed: Mapped[bool] = mapped_column(Boolean, default=False)
    priority: Mapped[str] = mapped_column(String(10), default="medium")
    due_date: Mapped[datetime | None] = mapped_column(nullable=True)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))

    owner: Mapped["User"] = relationship("User", back_populates="todos")
```

---

## Schemas

```python
# app/schemas/todo.py
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Literal

Priority = Literal["low", "medium", "high", "urgent"]

class TodoCreate(BaseModel):
    title: str = Field(..., min_length=1, max_length=200)
    description: str | None = None
    priority: Priority = "medium"
    due_date: datetime | None = None

class TodoUpdate(BaseModel):
    title: str | None = Field(None, min_length=1, max_length=200)
    description: str | None = None
    completed: bool | None = None
    priority: Priority | None = None
    due_date: datetime | None = None

class TodoResponse(BaseModel):
    id: int
    title: str
    description: str | None
    completed: bool
    priority: str
    due_date: datetime | None
    created_at: datetime
    model_config = {"from_attributes": True}
```

---

## Router

```python
# app/routers/todos.py
from fastapi import APIRouter, Depends, HTTPException, status
from app.dependencies.auth import CurrentUser
from app.dependencies.db import DBSession
from app.schemas.todo import TodoCreate, TodoUpdate, TodoResponse
from app.repositories.todo_repo import TodoRepository

router = APIRouter(prefix="/todos", tags=["todos"])


@router.get("/", response_model=list[TodoResponse])
async def list_todos(
    completed: bool | None = None,
    priority: str | None = None,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    return await repo.get_by_owner(current_user.id, completed=completed, priority=priority)


@router.post("/", response_model=TodoResponse, status_code=201)
async def create_todo(
    data: TodoCreate,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    return await repo.create({**data.model_dump(), "owner_id": current_user.id})


@router.get("/{todo_id}", response_model=TodoResponse)
async def get_todo(
    todo_id: int,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    todo = await repo.get_by_id(todo_id)
    if not todo or todo.owner_id != current_user.id:
        raise HTTPException(404, "Todo not found")
    return todo


@router.patch("/{todo_id}", response_model=TodoResponse)
async def update_todo(
    todo_id: int,
    data: TodoUpdate,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    todo = await repo.get_by_id(todo_id)
    if not todo or todo.owner_id != current_user.id:
        raise HTTPException(404, "Todo not found")
    return await repo.update(todo_id, data.model_dump(exclude_unset=True))


@router.delete("/{todo_id}", status_code=204)
async def delete_todo(
    todo_id: int,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    todo = await repo.get_by_id(todo_id)
    if not todo or todo.owner_id != current_user.id:
        raise HTTPException(404, "Todo not found")
    await repo.delete(todo_id)


@router.post("/{todo_id}/complete", response_model=TodoResponse)
async def complete_todo(
    todo_id: int,
    db: DBSession = Depends(),
    current_user: CurrentUser = Depends(),
):
    repo = TodoRepository(db)
    todo = await repo.get_by_id(todo_id)
    if not todo or todo.owner_id != current_user.id:
        raise HTTPException(404, "Todo not found")
    return await repo.update(todo_id, {"completed": True})
```

---

## Migrations to Create

```bash
# 1. First migration: create users table
alembic revision --autogenerate -m "create users table"
alembic upgrade head

# 2. Second migration: create todos table
alembic revision --autogenerate -m "create todos table"
alembic upgrade head

# 3. Add index migration
alembic revision -m "add index on todos owner_id"
# Edit: add op.create_index('ix_todos_owner_id', 'todos', ['owner_id'])
alembic upgrade head
```

---

## Tests to Write

```python
# Must test:
# - Register user
# - Login and get token
# - Create todo (authenticated)
# - Get todo list (only own todos)
# - Update todo
# - Delete todo
# - Cannot access other user's todos (403/404)
# - Validation errors
# - Unauthenticated requests (401)
```

---

## API Endpoints Summary

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
GET    /api/v1/auth/me

GET    /api/v1/todos              ?completed=false&priority=high
POST   /api/v1/todos
GET    /api/v1/todos/{id}
PATCH  /api/v1/todos/{id}
DELETE /api/v1/todos/{id}
POST   /api/v1/todos/{id}/complete
```

---

## Stretch Goals
- [ ] Tags for todos (many-to-many)
- [ ] Due date reminders (Celery task)
- [ ] Shared todos (multiple owners)
- [ ] Export as CSV
- [ ] Statistics endpoint (`GET /todos/stats`)
