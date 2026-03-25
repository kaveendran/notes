# 11 — FastAPI: Error Handling

## Error Response Standard

Always return consistent error shapes:

```json
{
  "error_code": "USER_NOT_FOUND",
  "message": "User with id 42 was not found",
  "details": null,
  "request_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## Custom Exception Classes

```python
# app/exceptions.py
from fastapi import status


class AppError(Exception):
    """Base application error."""
    status_code: int = 500
    error_code: str = "INTERNAL_ERROR"
    message: str = "An internal error occurred"

    def __init__(self, message: str | None = None, details=None):
        self.message = message or self.__class__.message
        self.details = details
        super().__init__(self.message)


class NotFoundError(AppError):
    status_code = status.HTTP_404_NOT_FOUND
    error_code = "NOT_FOUND"
    message = "Resource not found"


class ConflictError(AppError):
    status_code = status.HTTP_409_CONFLICT
    error_code = "CONFLICT"
    message = "Resource already exists"


class ValidationError(AppError):
    status_code = status.HTTP_422_UNPROCESSABLE_ENTITY
    error_code = "VALIDATION_ERROR"


class AuthenticationError(AppError):
    status_code = status.HTTP_401_UNAUTHORIZED
    error_code = "UNAUTHENTICATED"
    message = "Authentication required"


class AuthorizationError(AppError):
    status_code = status.HTTP_403_FORBIDDEN
    error_code = "FORBIDDEN"
    message = "Insufficient permissions"


class RateLimitError(AppError):
    status_code = status.HTTP_429_TOO_MANY_REQUESTS
    error_code = "RATE_LIMIT_EXCEEDED"


# Domain-specific
class UserNotFoundError(NotFoundError):
    error_code = "USER_NOT_FOUND"
    message = "User not found"


class EmailAlreadyExistsError(ConflictError):
    error_code = "EMAIL_EXISTS"
    message = "Email already registered"
```

---

## Global Exception Handlers

```python
# app/exception_handlers.py
import uuid
import logging
from fastapi import Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException
from pydantic import ValidationError as PydanticValidationError

logger = logging.getLogger(__name__)


def error_response(
    status_code: int,
    error_code: str,
    message: str,
    details=None,
    request_id: str | None = None,
) -> JSONResponse:
    return JSONResponse(
        status_code=status_code,
        content={
            "error_code": error_code,
            "message": message,
            "details": details,
            "request_id": request_id,
        },
    )


async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    request_id = getattr(request.state, "request_id", str(uuid.uuid4()))
    if exc.status_code >= 500:
        logger.exception(f"Server error: {exc.message}", exc_info=exc)
    return error_response(
        exc.status_code, exc.error_code, exc.message,
        details=exc.details, request_id=request_id,
    )


async def validation_error_handler(
    request: Request, exc: RequestValidationError
) -> JSONResponse:
    details = []
    for error in exc.errors():
        field = ".".join(str(x) for x in error["loc"] if x != "body")
        details.append({"field": field, "message": error["msg"], "type": error["type"]})

    return error_response(
        status.HTTP_422_UNPROCESSABLE_ENTITY,
        "VALIDATION_ERROR",
        "Request validation failed",
        details=details,
    )


async def http_error_handler(request: Request, exc: StarletteHTTPException) -> JSONResponse:
    return error_response(exc.status_code, "HTTP_ERROR", exc.detail)


async def unhandled_error_handler(request: Request, exc: Exception) -> JSONResponse:
    request_id = getattr(request.state, "request_id", str(uuid.uuid4()))
    logger.exception(f"Unhandled error: {exc}", exc_info=exc)
    return error_response(
        500, "INTERNAL_ERROR", "An unexpected error occurred",
        request_id=request_id,
    )


# Register in main.py
def register_exception_handlers(app: FastAPI):
    app.add_exception_handler(AppError, app_error_handler)
    app.add_exception_handler(RequestValidationError, validation_error_handler)
    app.add_exception_handler(StarletteHTTPException, http_error_handler)
    app.add_exception_handler(Exception, unhandled_error_handler)
```

---

## Using Custom Exceptions in Routes

```python
# In services or routes — just raise, handler catches it
@router.get("/users/{user_id}")
async def get_user(user_id: int, db: DBSession):
    user = await db.get(User, user_id)
    if not user:
        raise UserNotFoundError(f"User {user_id} not found")
    return user


@router.post("/users")
async def create_user(data: UserCreate, db: DBSession):
    existing = await user_repo.get_by_email(db, data.email)
    if existing:
        raise EmailAlreadyExistsError()
    return await user_repo.create(db, data)
```

---

## Structured Logging with Exception Context

```python
import structlog

logger = structlog.get_logger()

async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    request_id = getattr(request.state, "request_id", None)

    log = logger.bind(
        request_id=request_id,
        path=str(request.url),
        method=request.method,
        error_code=exc.error_code,
        status_code=exc.status_code,
    )

    if exc.status_code >= 500:
        log.error("Server error", exc_info=exc)
    elif exc.status_code >= 400:
        log.warning("Client error", message=exc.message)

    return error_response(...)
```

---

## Next Steps
→ `12_WEBSOCKETS.md` — Real-time communication
