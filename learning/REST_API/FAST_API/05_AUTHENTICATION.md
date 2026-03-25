# 05 — FastAPI: Authentication & Security

## Authentication Flow

```
Client                    FastAPI                    Database
  │                          │                           │
  ├──POST /auth/login ──────►│                           │
  │   {email, password}      ├── verify password ───────►│
  │                          │◄── user found ────────────┤
  │◄── {access_token,        │                           │
  │     refresh_token} ──────┤                           │
  │                          │                           │
  ├──GET /users/me ─────────►│                           │
  │   Authorization: Bearer  ├── decode token            │
  │                          ├── get user ───────────────►│
  │◄── {user data} ──────────┤◄── user ──────────────────┤
```

---

## Password Hashing

```python
# app/security.py
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

---

## JWT Token Creation & Verification

```python
# app/security.py (continued)
from jose import JWTError, jwt
from datetime import datetime, timedelta, timezone
from app.config import settings


def create_access_token(subject: str | int, expires_delta: timedelta | None = None) -> str:
    expire = datetime.now(timezone.utc) + (
        expires_delta or timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    payload = {
        "sub": str(subject),
        "exp": expire,
        "iat": datetime.now(timezone.utc),
        "type": "access",
    }
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)


def create_refresh_token(subject: str | int) -> str:
    expire = datetime.now(timezone.utc) + timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS)
    payload = {
        "sub": str(subject),
        "exp": expire,
        "type": "refresh",
    }
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)


def decode_token(token: str) -> dict:
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
        return payload
    except JWTError:
        raise HTTPException(
            status_code=401,
            detail="Could not validate credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )
```

---

## OAuth2 Password Bearer

```python
# app/dependencies/auth.py
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session
from typing import Annotated

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")


async def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    db: Annotated[AsyncSession, Depends(get_db)],
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    payload = decode_token(token)
    if payload.get("type") != "access":
        raise credentials_exception

    user_id = payload.get("sub")
    if user_id is None:
        raise credentials_exception

    user = await db.get(User, int(user_id))
    if user is None:
        raise credentials_exception
    return user


async def get_active_user(
    current_user: Annotated[User, Depends(get_current_user)],
) -> User:
    if not current_user.is_active:
        raise HTTPException(400, "Inactive user account")
    return current_user


# Type aliases
CurrentUser = Annotated[User, Depends(get_active_user)]
```

---

## Auth Router

```python
# app/routers/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm

router = APIRouter()


class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"


@router.post("/login", response_model=TokenResponse)
async def login(
    form_data: Annotated[OAuth2PasswordRequestForm, Depends()],
    db: DBSession,
):
    # OAuth2PasswordRequestForm has: username, password, scope, grant_type
    user = await get_user_by_email(db, form_data.username)
    if not user or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect email or password",
        )
    if not user.is_active:
        raise HTTPException(400, "Account is disabled")

    return TokenResponse(
        access_token=create_access_token(user.id),
        refresh_token=create_refresh_token(user.id),
    )


@router.post("/refresh", response_model=TokenResponse)
async def refresh_token(
    refresh_token: str,
    db: DBSession,
):
    payload = decode_token(refresh_token)
    if payload.get("type") != "refresh":
        raise HTTPException(401, "Invalid refresh token")

    user = await db.get(User, int(payload["sub"]))
    if not user or not user.is_active:
        raise HTTPException(401, "Invalid token")

    return TokenResponse(
        access_token=create_access_token(user.id),
        refresh_token=create_refresh_token(user.id),
    )


@router.post("/logout", status_code=204)
async def logout(current_user: CurrentUser):
    # Stateless JWT: add token to blacklist in Redis
    # await redis.setex(f"blacklist:{token}", expire, "1")
    return


@router.get("/me", response_model=UserResponse)
async def get_me(current_user: CurrentUser):
    return current_user
```

---

## Role-Based Access Control (RBAC)

```python
from enum import Enum
from functools import wraps

class Role(str, Enum):
    admin = "admin"
    moderator = "moderator"
    user = "user"


def require_role(*roles: Role):
    """Factory that returns a dependency checking user role."""
    async def role_checker(
        current_user: Annotated[User, Depends(get_active_user)]
    ) -> User:
        if current_user.role not in roles:
            raise HTTPException(
                status_code=403,
                detail=f"Required roles: {[r.value for r in roles]}",
            )
        return current_user
    return role_checker


# Usage
@router.delete("/users/{id}")
async def delete_user(
    id: int,
    admin: Annotated[User, Depends(require_role(Role.admin))],
):
    ...

@router.post("/posts/{id}/moderate")
async def moderate_post(
    id: int,
    moderator: Annotated[User, Depends(require_role(Role.admin, Role.moderator))],
):
    ...
```

---

## API Key Authentication

```python
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=True)

API_KEYS = {"key-123": "service-a", "key-456": "service-b"}

async def verify_api_key(
    api_key: Annotated[str, Depends(api_key_header)],
) -> str:
    if api_key not in API_KEYS:
        raise HTTPException(status_code=403, detail="Invalid API key")
    return API_KEYS[api_key]


@app.get("/internal/data", dependencies=[Depends(verify_api_key)])
def internal_endpoint():
    ...
```

---

## Security Best Practices

```python
# 1. Always use HTTPS in production (set in nginx/load balancer)
# 2. Short-lived access tokens (15-30 min)
# 3. Longer refresh tokens (7-30 days)
# 4. Store refresh tokens server-side (Redis) for revocation
# 5. Use secure, httponly cookies for web clients
# 6. Rate limit auth endpoints

# Token blacklist with Redis
from redis.asyncio import Redis

async def blacklist_token(redis: Redis, token: str, expire: int):
    await redis.setex(f"blacklist:{token}", expire, "1")

async def is_token_blacklisted(redis: Redis, token: str) -> bool:
    return await redis.exists(f"blacklist:{token}") > 0
```

---

## Next Steps
→ `06_DATABASE.md` — SQLAlchemy + async DB integration
