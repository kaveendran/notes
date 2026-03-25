# 09 — FastAPI: Background Tasks & Celery

## FastAPI BackgroundTasks (Simple)

Built-in — runs after response is sent, in the same process.

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str, name: str):
    # Runs after response is returned to client
    email_client.send(
        to=email,
        subject="Welcome!",
        body=f"Hello {name}, welcome to our platform!"
    )

def log_activity(user_id: int, action: str):
    activity_log.write(user_id, action)


@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(
    data: UserCreate,
    background_tasks: BackgroundTasks,
    db: DBSession,
):
    user = await user_service.create(data, db)

    # Schedule background tasks
    background_tasks.add_task(send_welcome_email, user.email, user.name)
    background_tasks.add_task(log_activity, user.id, "registered")

    return user   # Response sent immediately, tasks run after
```

**Limitations of BackgroundTasks:**
- Tied to the request lifecycle
- No retry on failure
- No monitoring/visibility
- Can't run on a separate machine
- Not suitable for long-running tasks

---

## Celery (Production Background Processing)

```bash
pip install celery redis flower
```

### Celery Setup

```python
# app/worker.py
from celery import Celery
from app.config import settings

celery_app = Celery(
    "myapi",
    broker=settings.REDIS_URL,
    backend=settings.REDIS_URL,
    include=["app.tasks.email", "app.tasks.notifications"],
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_acks_late=True,           # Ack after completion (safer)
    worker_prefetch_multiplier=1,  # Don't prefetch too many tasks
    task_routes={
        "app.tasks.email.*": {"queue": "email"},
        "app.tasks.notifications.*": {"queue": "notifications"},
        "app.tasks.heavy.*": {"queue": "heavy"},
    },
    beat_schedule={
        "cleanup-expired-tokens": {
            "task": "app.tasks.maintenance.cleanup_expired_tokens",
            "schedule": 3600.0,  # Every hour
        },
        "daily-report": {
            "task": "app.tasks.reports.send_daily_report",
            "schedule": crontab(hour=9, minute=0),
        },
    },
)
```

### Defining Tasks

```python
# app/tasks/email.py
from app.worker import celery_app
from celery import Task
import logging

logger = logging.getLogger(__name__)


class EmailTask(Task):
    """Base task with error handling."""
    abstract = True

    def on_failure(self, exc, task_id, args, kwargs, einfo):
        logger.error(f"Task {task_id} failed: {exc}")
        # Could send alert to Slack, etc.


@celery_app.task(
    bind=True,
    base=EmailTask,
    name="app.tasks.email.send_welcome_email",
    max_retries=3,
    default_retry_delay=60,
    queue="email",
)
def send_welcome_email(self, user_id: int, email: str, name: str):
    """Send welcome email — retries up to 3 times on failure."""
    try:
        email_client.send(
            to=email,
            subject="Welcome!",
            template="welcome",
            context={"name": name},
        )
        logger.info(f"Welcome email sent to {email}")
    except EmailException as exc:
        logger.warning(f"Email failed, retrying: {exc}")
        raise self.retry(exc=exc, countdown=60 * (self.request.retries + 1))


@celery_app.task(name="app.tasks.email.send_password_reset")
def send_password_reset(email: str, reset_token: str):
    reset_link = f"https://myapp.com/reset?token={reset_token}"
    email_client.send(
        to=email,
        subject="Password Reset",
        body=f"Click to reset: {reset_link}",
    )
```

### Using Celery in FastAPI

```python
from app.tasks.email import send_welcome_email, send_password_reset

@router.post("/users", response_model=UserResponse, status_code=201)
async def create_user(data: UserCreate, db: DBSession):
    user = await user_service.create(data, db)

    # Dispatch to Celery (non-blocking, runs in worker)
    send_welcome_email.delay(user.id, user.email, user.name)

    return user


@router.post("/auth/forgot-password")
async def forgot_password(email: str, db: DBSession):
    user = await user_repo.get_by_email(db, email)
    if user:
        token = create_reset_token(user.id)
        # Apply in 5 minutes, not immediately
        send_password_reset.apply_async(
            args=[email, token],
            countdown=5,
        )
    return {"message": "If the email exists, you'll receive a reset link"}
```

### Task Chains & Groups

```python
from celery import chain, group, chord

# Chain: run sequentially
workflow = chain(
    validate_csv.s(file_path),
    process_rows.s(),
    generate_report.s(),
    send_report_email.s(recipient_email),
)
workflow.delay()


# Group: run in parallel
parallel_tasks = group(
    send_confirmation_email.s(user_id),
    create_default_settings.s(user_id),
    track_signup_event.s(user_id),
)
parallel_tasks.delay()


# Chord: parallel tasks + callback when all done
result = chord(
    group(process_chunk.s(chunk) for chunk in chunks),
)(merge_results.s())
```

---

## Running Celery

```bash
# Start worker
celery -A app.worker worker --loglevel=info --concurrency=4 -Q default,email

# Start beat scheduler (for periodic tasks)
celery -A app.worker beat --loglevel=info

# Flower (web monitoring UI)
celery -A app.worker flower --port=5555
# Open: http://localhost:5555
```

```yaml
# docker-compose.yml additions
worker:
  build: .
  command: celery -A app.worker worker --loglevel=info --concurrency=4
  environment:
    - REDIS_URL=redis://redis:6379

beat:
  build: .
  command: celery -A app.worker beat --loglevel=info
  depends_on:
    - redis

flower:
  build: .
  command: celery -A app.worker flower
  ports:
    - "5555:5555"
```

---

## Choosing: BackgroundTasks vs Celery

| Need | Use |
|------|-----|
| Simple, fast task (email) | BackgroundTasks |
| Task must survive server restart | Celery |
| Task needs retry on failure | Celery |
| Long-running task (>30s) | Celery |
| Need task monitoring | Celery |
| Run on separate machine | Celery |
| Scheduled/cron tasks | Celery Beat |

---

## Next Steps
→ `10_TESTING.md` — Testing FastAPI applications
