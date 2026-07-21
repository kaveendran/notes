# 02 — Project: Production-Like REST API with FastAPI

Parent: [[../00_INDEX]]

> Build a Task management API with full CRUD, validation, pagination, filtering, error handling. Two versions: in-memory first, then SQLite + SQLAlchemy.

---

## What we're building

```
GET    /tasks                   → list tasks (with filtering, sorting, pagination)
POST   /tasks                   → create a task
GET    /tasks/{id}              → get one task
PUT    /tasks/{id}              → replace a task entirely
PATCH  /tasks/{id}              → partially update a task
DELETE /tasks/{id}              → delete a task
GET    /tasks/{id}/comments     → list comments on a task
POST   /tasks/{id}/comments     → add a comment
```

---

## Setup

```bash
# Create project directory
mkdir task-api && cd task-api

# Create virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# Install dependencies
pip install fastapi uvicorn[standard] pydantic

# For the SQLite version, also install:
pip install sqlalchemy

# Run the server
uvicorn main:app --reload --port 8000
```

---

## Part 1: In-Memory Implementation

### Project Structure

```
task-api/
├── main.py           ← app entry point, routes
├── models.py         ← Pydantic schemas
└── storage.py        ← in-memory "database"
```

### models.py — Pydantic Schemas

```python
# models.py
from pydantic import BaseModel, Field, field_validator
from datetime import datetime, date
from typing import Optional
from enum import Enum


class TaskStatus(str, Enum):
    """Using str+Enum makes FastAPI serialize it as a string in JSON"""
    open = "open"
    in_progress = "in_progress"
    done = "done"


class TaskPriority(str, Enum):
    low = "low"
    medium = "medium"
    high = "high"


# ── Request schemas (what the client sends) ──────────────────────────────────

class TaskCreate(BaseModel):
    """Schema for POST /tasks — all required fields"""
    title: str = Field(..., min_length=1, max_length=200, description="Task title")
    description: Optional[str] = Field(None, max_length=2000)
    priority: TaskPriority = TaskPriority.medium
    due_date: Optional[date] = None

    @field_validator("title")
    @classmethod
    def title_not_whitespace(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("title cannot be only whitespace")
        return v.strip()


class TaskUpdate(BaseModel):
    """Schema for PUT /tasks/{id} — full replacement (all fields required)"""
    title: str = Field(..., min_length=1, max_length=200)
    description: Optional[str] = Field(None, max_length=2000)
    status: TaskStatus = TaskStatus.open
    priority: TaskPriority = TaskPriority.medium
    due_date: Optional[date] = None


class TaskPatch(BaseModel):
    """Schema for PATCH /tasks/{id} — all fields optional"""
    title: Optional[str] = Field(None, min_length=1, max_length=200)
    description: Optional[str] = None
    status: Optional[TaskStatus] = None
    priority: Optional[TaskPriority] = None
    due_date: Optional[date] = None


class CommentCreate(BaseModel):
    text: str = Field(..., min_length=1, max_length=1000)
    author: str = Field(..., min_length=1, max_length=100)


# ── Response schemas (what the server returns) ───────────────────────────────

class TaskResponse(BaseModel):
    """Full task representation returned to clients"""
    id: int
    title: str
    description: Optional[str]
    status: TaskStatus
    priority: TaskPriority
    due_date: Optional[date]
    created_at: datetime
    updated_at: datetime

    model_config = {"from_attributes": True}  # allows ORM mode (SQLAlchemy)


class CommentResponse(BaseModel):
    id: int
    task_id: int
    text: str
    author: str
    created_at: datetime

    model_config = {"from_attributes": True}


class PaginatedTaskResponse(BaseModel):
    """Paginated list response with metadata"""
    data: list[TaskResponse]
    total: int
    page: int
    per_page: int
    total_pages: int


class ErrorResponse(BaseModel):
    """Standard error response shape"""
    detail: str
    code: Optional[str] = None  # machine-readable error code
```

### storage.py — In-Memory Store

```python
# storage.py
from datetime import datetime
from models import TaskStatus, TaskPriority
from typing import Optional


class InMemoryStore:
    """
    Simple dict-based storage. Not thread-safe (fine for learning;
    use a real DB for production).
    """

    def __init__(self):
        self._tasks: dict[int, dict] = {}
        self._comments: dict[int, dict] = {}
        self._task_id_counter = 1
        self._comment_id_counter = 1

    # ── Tasks ────────────────────────────────────────────────────────────────

    def create_task(self, data: dict) -> dict:
        now = datetime.utcnow()
        task = {
            "id": self._task_id_counter,
            "title": data["title"],
            "description": data.get("description"),
            "status": data.get("status", TaskStatus.open),
            "priority": data.get("priority", TaskPriority.medium),
            "due_date": data.get("due_date"),
            "created_at": now,
            "updated_at": now,
        }
        self._tasks[self._task_id_counter] = task
        self._task_id_counter += 1
        return task

    def get_task(self, task_id: int) -> Optional[dict]:
        return self._tasks.get(task_id)

    def list_tasks(
        self,
        status: Optional[str] = None,
        priority: Optional[str] = None,
        sort_by: str = "created_at",
        order: str = "desc",
        page: int = 1,
        per_page: int = 20,
    ) -> tuple[list[dict], int]:
        """Returns (items_for_page, total_count)"""
        items = list(self._tasks.values())

        # Filtering
        if status:
            items = [t for t in items if t["status"] == status]
        if priority:
            items = [t for t in items if t["priority"] == priority]

        # Sorting
        reverse = order == "desc"
        valid_sort_fields = {"created_at", "updated_at", "due_date", "title", "priority"}
        if sort_by in valid_sort_fields:
            # Handle None values in sort (push them to the end)
            items.sort(
                key=lambda t: (t[sort_by] is None, t[sort_by]),
                reverse=reverse,
            )

        total = len(items)

        # Pagination
        start = (page - 1) * per_page
        end = start + per_page
        return items[start:end], total

    def update_task(self, task_id: int, data: dict) -> Optional[dict]:
        """Full replacement (PUT)"""
        task = self._tasks.get(task_id)
        if task is None:
            return None
        # Preserve immutable fields
        data["id"] = task["id"]
        data["created_at"] = task["created_at"]
        data["updated_at"] = datetime.utcnow()
        self._tasks[task_id] = data
        return data

    def patch_task(self, task_id: int, updates: dict) -> Optional[dict]:
        """Partial update (PATCH) — only provided fields change"""
        task = self._tasks.get(task_id)
        if task is None:
            return None
        for key, value in updates.items():
            if value is not None:
                task[key] = value
        task["updated_at"] = datetime.utcnow()
        return task

    def delete_task(self, task_id: int) -> bool:
        if task_id not in self._tasks:
            return False
        del self._tasks[task_id]
        # Also delete comments for this task
        self._comments = {
            cid: c for cid, c in self._comments.items()
            if c["task_id"] != task_id
        }
        return True

    # ── Comments ─────────────────────────────────────────────────────────────

    def add_comment(self, task_id: int, data: dict) -> Optional[dict]:
        if task_id not in self._tasks:
            return None
        comment = {
            "id": self._comment_id_counter,
            "task_id": task_id,
            "text": data["text"],
            "author": data["author"],
            "created_at": datetime.utcnow(),
        }
        self._comments[self._comment_id_counter] = comment
        self._comment_id_counter += 1
        return comment

    def list_comments(self, task_id: int) -> list[dict]:
        return [c for c in self._comments.values() if c["task_id"] == task_id]


# Singleton store (module-level — shared across the app process)
store = InMemoryStore()
```

### main.py — Routes

```python
# main.py
from fastapi import FastAPI, HTTPException, Query, status
from fastapi.responses import JSONResponse
from typing import Optional
import math

from models import (
    TaskCreate, TaskUpdate, TaskPatch, CommentCreate,
    TaskResponse, CommentResponse, PaginatedTaskResponse, ErrorResponse,
    TaskStatus, TaskPriority,
)
from storage import store

app = FastAPI(
    title="Task API",
    description="A production-like task management REST API",
    version="1.0.0",
)


# ── Exception Handlers ───────────────────────────────────────────────────────

@app.exception_handler(404)
async def not_found_handler(request, exc):
    return JSONResponse(
        status_code=404,
        content={"detail": "Resource not found", "code": "NOT_FOUND"},
    )


# ── Health check ─────────────────────────────────────────────────────────────

@app.get("/health", tags=["Meta"])
def health_check():
    return {"status": "ok"}


# ── Tasks Collection ─────────────────────────────────────────────────────────

@app.get(
    "/tasks",
    response_model=PaginatedTaskResponse,
    tags=["Tasks"],
    summary="List tasks",
)
def list_tasks(
    # Filtering
    status: Optional[TaskStatus] = Query(None, description="Filter by status"),
    priority: Optional[TaskPriority] = Query(None, description="Filter by priority"),
    # Sorting
    sort_by: str = Query("created_at", description="Field to sort by"),
    order: str = Query("desc", pattern="^(asc|desc)$", description="Sort order"),
    # Pagination
    page: int = Query(1, ge=1, description="Page number (1-indexed)"),
    per_page: int = Query(20, ge=1, le=100, description="Items per page (max 100)"),
):
    items, total = store.list_tasks(
        status=status,
        priority=priority,
        sort_by=sort_by,
        order=order,
        page=page,
        per_page=per_page,
    )
    return PaginatedTaskResponse(
        data=[TaskResponse(**item) for item in items],
        total=total,
        page=page,
        per_page=per_page,
        total_pages=math.ceil(total / per_page) if total > 0 else 0,
    )


@app.post(
    "/tasks",
    response_model=TaskResponse,
    status_code=status.HTTP_201_CREATED,
    tags=["Tasks"],
    summary="Create a task",
)
def create_task(task: TaskCreate):
    created = store.create_task(task.model_dump())
    return TaskResponse(**created)


# ── Individual Task ───────────────────────────────────────────────────────────

@app.get(
    "/tasks/{task_id}",
    response_model=TaskResponse,
    tags=["Tasks"],
    summary="Get a task by ID",
)
def get_task(task_id: int):
    task = store.get_task(task_id)
    if task is None:
        raise HTTPException(
            status_code=404,
            detail=f"Task with id={task_id} not found",
        )
    return TaskResponse(**task)


@app.put(
    "/tasks/{task_id}",
    response_model=TaskResponse,
    tags=["Tasks"],
    summary="Replace a task (full update)",
)
def replace_task(task_id: int, task: TaskUpdate):
    # Check it exists first — return 404 not silently create
    existing = store.get_task(task_id)
    if existing is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    updated = store.update_task(task_id, task.model_dump())
    return TaskResponse(**updated)


@app.patch(
    "/tasks/{task_id}",
    response_model=TaskResponse,
    tags=["Tasks"],
    summary="Partially update a task",
)
def patch_task(task_id: int, task: TaskPatch):
    existing = store.get_task(task_id)
    if existing is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    # Only pass fields that were actually provided (not None)
    updates = {k: v for k, v in task.model_dump().items() if v is not None}

    if not updates:
        raise HTTPException(
            status_code=400,
            detail="No fields to update — all values were null",
        )

    updated = store.patch_task(task_id, updates)
    return TaskResponse(**updated)


@app.delete(
    "/tasks/{task_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    tags=["Tasks"],
    summary="Delete a task",
)
def delete_task(task_id: int):
    deleted = store.delete_task(task_id)
    if not deleted:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    # 204 — no body returned


# ── Task Comments ─────────────────────────────────────────────────────────────

@app.get(
    "/tasks/{task_id}/comments",
    response_model=list[CommentResponse],
    tags=["Comments"],
)
def list_comments(task_id: int):
    if store.get_task(task_id) is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    comments = store.list_comments(task_id)
    return [CommentResponse(**c) for c in comments]


@app.post(
    "/tasks/{task_id}/comments",
    response_model=CommentResponse,
    status_code=status.HTTP_201_CREATED,
    tags=["Comments"],
)
def add_comment(task_id: int, comment: CommentCreate):
    result = store.add_comment(task_id, comment.model_dump())
    if result is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    return CommentResponse(**result)
```

---

## curl Examples

```bash
# Start server
uvicorn main:app --reload --port 8000

# ── Create tasks ──────────────────────────────────────────────────────────────
curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy milk", "priority": "high", "due_date": "2026-04-05"}'

curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Read REST book", "priority": "medium"}'

curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Exercise", "priority": "low"}'

# ── List all tasks ────────────────────────────────────────────────────────────
curl -s http://localhost:8000/tasks | python -m json.tool

# ── Filter by priority ────────────────────────────────────────────────────────
curl -s "http://localhost:8000/tasks?priority=high"

# ── Filter + sort + paginate ──────────────────────────────────────────────────
curl -s "http://localhost:8000/tasks?status=open&sort_by=priority&order=asc&page=1&per_page=10"

# ── Get a single task ─────────────────────────────────────────────────────────
curl -s http://localhost:8000/tasks/1 | python -m json.tool

# ── Full update (PUT) ─────────────────────────────────────────────────────────
curl -s -X PUT http://localhost:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy milk and eggs", "status": "in_progress", "priority": "high"}'

# ── Partial update (PATCH) ────────────────────────────────────────────────────
curl -s -X PATCH http://localhost:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'

# ── Delete ────────────────────────────────────────────────────────────────────
curl -s -X DELETE http://localhost:8000/tasks/3
# (empty body, 204 status)

# Check it's gone:
curl -s http://localhost:8000/tasks/3
# {"detail": "Task with id=3 not found"}

# ── Comments ──────────────────────────────────────────────────────────────────
curl -s -X POST http://localhost:8000/tasks/1/comments \
  -H "Content-Type: application/json" \
  -d '{"text": "Picked up 2% milk", "author": "Alice"}'

curl -s http://localhost:8000/tasks/1/comments | python -m json.tool

# ── Validation errors (422) ───────────────────────────────────────────────────
curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": ""}'
# 422 Unprocessable Entity — title too short

curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Valid", "priority": "urgent"}'
# 422 — priority must be one of low/medium/high

# ── Interactive docs ──────────────────────────────────────────────────────────
# Open in browser: http://localhost:8000/docs   (Swagger UI)
# Open in browser: http://localhost:8000/redoc  (ReDoc)
```

---

## Response Schemas

### Task object

```json
{
  "id": 1,
  "title": "Buy milk",
  "description": null,
  "status": "open",
  "priority": "high",
  "due_date": "2026-04-05",
  "created_at": "2026-04-01T10:00:00",
  "updated_at": "2026-04-01T10:00:00"
}
```

### Paginated list

```json
{
  "data": [
    { "id": 1, "title": "Buy milk", "status": "open", ... },
    { "id": 2, "title": "Read REST book", "status": "open", ... }
  ],
  "total": 47,
  "page": 1,
  "per_page": 20,
  "total_pages": 3
}
```

### Error response

```json
{
  "detail": "Task with id=99 not found"
}
```

### Validation error (422 from FastAPI/Pydantic)

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "title"],
      "msg": "String should have at least 1 character",
      "input": "",
      "ctx": { "min_length": 1 }
    }
  ]
}
```

---

## Part 2: SQLite + SQLAlchemy

Replace the in-memory store with a real database. The routes and Pydantic schemas stay identical.

### Additional setup

```bash
pip install sqlalchemy
```

### database.py

```python
# database.py
from sqlalchemy import create_engine, Column, Integer, String, DateTime, Date, ForeignKey, Text
from sqlalchemy.orm import DeclarativeBase, Session, relationship
from datetime import datetime

DATABASE_URL = "sqlite:///./tasks.db"

engine = create_engine(
    DATABASE_URL,
    # SQLite needs this flag for multi-threaded FastAPI use
    connect_args={"check_same_thread": False},
)


class Base(DeclarativeBase):
    pass


class TaskModel(Base):
    __tablename__ = "tasks"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    description = Column(Text, nullable=True)
    status = Column(String(20), default="open", nullable=False)
    priority = Column(String(20), default="medium", nullable=False)
    due_date = Column(Date, nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow, nullable=False)

    comments = relationship("CommentModel", back_populates="task", cascade="all, delete-orphan")


class CommentModel(Base):
    __tablename__ = "comments"

    id = Column(Integer, primary_key=True, index=True)
    task_id = Column(Integer, ForeignKey("tasks.id"), nullable=False, index=True)
    text = Column(Text, nullable=False)
    author = Column(String(100), nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)

    task = relationship("TaskModel", back_populates="comments")


def create_tables():
    Base.metadata.create_all(bind=engine)


def get_db():
    """
    FastAPI dependency — yields a DB session, closes it after request.
    Usage: db: Session = Depends(get_db)
    """
    db = Session(engine)
    try:
        yield db
    finally:
        db.close()
```

### main_db.py — Routes with SQLAlchemy

```python
# main_db.py
from fastapi import FastAPI, HTTPException, Query, Depends, status
from sqlalchemy.orm import Session
from sqlalchemy import asc, desc
from typing import Optional
import math

from models import (
    TaskCreate, TaskUpdate, TaskPatch, CommentCreate,
    TaskResponse, CommentResponse, PaginatedTaskResponse,
    TaskStatus, TaskPriority,
)
from database import TaskModel, CommentModel, get_db, create_tables
from datetime import datetime

app = FastAPI(title="Task API — SQLite", version="2.0.0")


@app.on_event("startup")
def startup():
    create_tables()


@app.get("/health")
def health():
    return {"status": "ok", "storage": "sqlite"}


@app.get("/tasks", response_model=PaginatedTaskResponse, tags=["Tasks"])
def list_tasks(
    status: Optional[TaskStatus] = Query(None),
    priority: Optional[TaskPriority] = Query(None),
    sort_by: str = Query("created_at"),
    order: str = Query("desc", pattern="^(asc|desc)$"),
    page: int = Query(1, ge=1),
    per_page: int = Query(20, ge=1, le=100),
    db: Session = Depends(get_db),
):
    query = db.query(TaskModel)

    # Filtering
    if status:
        query = query.filter(TaskModel.status == status)
    if priority:
        query = query.filter(TaskModel.priority == priority)

    # Sorting
    sort_column = getattr(TaskModel, sort_by, TaskModel.created_at)
    sort_fn = desc if order == "desc" else asc
    query = query.order_by(sort_fn(sort_column))

    total = query.count()
    items = query.offset((page - 1) * per_page).limit(per_page).all()

    return PaginatedTaskResponse(
        data=[TaskResponse.model_validate(item) for item in items],
        total=total,
        page=page,
        per_page=per_page,
        total_pages=math.ceil(total / per_page) if total > 0 else 0,
    )


@app.post("/tasks", response_model=TaskResponse, status_code=201, tags=["Tasks"])
def create_task(task: TaskCreate, db: Session = Depends(get_db)):
    db_task = TaskModel(**task.model_dump())
    db.add(db_task)
    db.commit()
    db.refresh(db_task)  # reload from DB to get generated ID, timestamps
    return TaskResponse.model_validate(db_task)


@app.get("/tasks/{task_id}", response_model=TaskResponse, tags=["Tasks"])
def get_task(task_id: int, db: Session = Depends(get_db)):
    task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if task is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    return TaskResponse.model_validate(task)


@app.put("/tasks/{task_id}", response_model=TaskResponse, tags=["Tasks"])
def replace_task(task_id: int, task: TaskUpdate, db: Session = Depends(get_db)):
    db_task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if db_task is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    for field, value in task.model_dump().items():
        setattr(db_task, field, value)
    db_task.updated_at = datetime.utcnow()

    db.commit()
    db.refresh(db_task)
    return TaskResponse.model_validate(db_task)


@app.patch("/tasks/{task_id}", response_model=TaskResponse, tags=["Tasks"])
def patch_task(task_id: int, task: TaskPatch, db: Session = Depends(get_db)):
    db_task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if db_task is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    updates = {k: v for k, v in task.model_dump().items() if v is not None}
    if not updates:
        raise HTTPException(status_code=400, detail="No fields to update")

    for field, value in updates.items():
        setattr(db_task, field, value)
    db_task.updated_at = datetime.utcnow()

    db.commit()
    db.refresh(db_task)
    return TaskResponse.model_validate(db_task)


@app.delete("/tasks/{task_id}", status_code=204, tags=["Tasks"])
def delete_task(task_id: int, db: Session = Depends(get_db)):
    db_task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if db_task is None:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    db.delete(db_task)
    db.commit()


@app.get("/tasks/{task_id}/comments", response_model=list[CommentResponse], tags=["Comments"])
def list_comments(task_id: int, db: Session = Depends(get_db)):
    if not db.query(TaskModel).filter(TaskModel.id == task_id).first():
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    comments = db.query(CommentModel).filter(CommentModel.task_id == task_id).all()
    return [CommentResponse.model_validate(c) for c in comments]


@app.post("/tasks/{task_id}/comments", response_model=CommentResponse, status_code=201, tags=["Comments"])
def add_comment(task_id: int, comment: CommentCreate, db: Session = Depends(get_db)):
    if not db.query(TaskModel).filter(TaskModel.id == task_id).first():
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    db_comment = CommentModel(task_id=task_id, **comment.model_dump())
    db.add(db_comment)
    db.commit()
    db.refresh(db_comment)
    return CommentResponse.model_validate(db_comment)
```

Run the SQLite version:
```bash
uvicorn main_db:app --reload --port 8000
# tasks.db is created automatically on startup
```

---

## Key Patterns Explained

### Why `Depends(get_db)`?

FastAPI's dependency injection system. `get_db` is a generator — it yields a session and the `finally` block guarantees it's closed, even if the request handler raises an exception.

```python
# Without Depends — you'd have to manage this manually in every route:
def create_task(task: TaskCreate):
    db = Session(engine)
    try:
        ...
        db.commit()
    except:
        db.rollback()
        raise
    finally:
        db.close()

# With Depends — clean, declarative:
def create_task(task: TaskCreate, db: Session = Depends(get_db)):
    ...
```

### Why separate TaskCreate / TaskUpdate / TaskPatch?

```python
# POST /tasks — client shouldn't set id, created_at, updated_at
class TaskCreate(BaseModel):
    title: str              # required
    description: Optional[str] = None
    priority: TaskPriority = TaskPriority.medium

# PUT /tasks/{id} — full replacement, all fields required
class TaskUpdate(BaseModel):
    title: str              # required
    status: TaskStatus      # required (can't omit in a full replace)
    priority: TaskPriority  # required

# PATCH /tasks/{id} — partial update, all optional
class TaskPatch(BaseModel):
    title: Optional[str] = None
    status: Optional[TaskStatus] = None
    priority: Optional[TaskPriority] = None
```

### Why 201 + Location header for POST?

```python
# REST convention:
# POST /tasks → 201 Created
# Response header: Location: /tasks/42
# Response body: the created resource

@app.post("/tasks", status_code=201)
def create_task(...):
    ...
    # FastAPI doesn't set Location automatically — add it manually if needed:
    from fastapi.responses import JSONResponse
    return JSONResponse(
        status_code=201,
        content=task_data,
        headers={"Location": f"/tasks/{task_data['id']}"},
    )
```

### Pagination pattern

```
GET /tasks?page=2&per_page=20

Response:
{
  "data": [...],
  "total": 47,       ← total items matching the filter
  "page": 2,
  "per_page": 20,
  "total_pages": 3   ← ceil(47 / 20)
}
```

Cursor-based pagination (better for large datasets — no offset scan):
```
GET /tasks?cursor=eyJpZCI6IDIwfQ&per_page=20
```

The cursor encodes the last seen item's position (e.g., base64({"id": 20})). Next page query: `WHERE id > 20 LIMIT 20`. No table scan of skipped rows.

---

## What you learned

- Pydantic separates input validation from output serialization — use different models for Create/Update/Patch/Response
- FastAPI's `Depends()` handles cross-cutting concerns (DB sessions, auth, rate limiting) cleanly
- The in-memory → SQLAlchemy migration required zero changes to routes — the separation of concerns paid off
- `model_validate()` with `from_attributes=True` is how Pydantic v2 handles ORM objects
- 422 is FastAPI/Pydantic's automatic validation error — you get it for free
- Pagination: always return `total` so clients know how many pages there are
