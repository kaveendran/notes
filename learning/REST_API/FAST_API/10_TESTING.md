# 10 — FastAPI: Testing

## Setup

```bash
pip install pytest pytest-asyncio httpx pytest-cov factory-boy faker
```

```ini
# pytest.ini
[pytest]
asyncio_mode = auto
testpaths = tests
env_files = .env.test
```

---

## TestClient (Sync)

```python
# tests/test_main.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}

def test_create_user():
    response = client.post("/api/v1/users", json={
        "name": "Alice",
        "email": "alice@test.com",
        "password": "SecurePass123!",
        "confirm_password": "SecurePass123!",
    })
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "alice@test.com"
    assert "password" not in data   # Never expose password!
```

---

## Async Test Client

```python
# tests/conftest.py
import pytest
import pytest_asyncio
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from app.main import app
from app.database import Base
from app.dependencies.db import get_db

TEST_DATABASE_URL = "sqlite+aiosqlite:///./test.db"

@pytest.fixture(scope="session")
def anyio_backend():
    return "asyncio"


@pytest_asyncio.fixture(scope="session")
async def test_engine():
    engine = create_async_engine(TEST_DATABASE_URL, echo=True)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()


@pytest_asyncio.fixture
async def db_session(test_engine):
    TestSession = async_sessionmaker(test_engine, expire_on_commit=False)
    async with TestSession() as session:
        yield session
        await session.rollback()   # Rollback after each test!


@pytest_asyncio.fixture
async def client(db_session):
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db

    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as ac:
        yield ac

    app.dependency_overrides.clear()
```

---

## Testing Routes

```python
# tests/test_users.py
import pytest
from httpx import AsyncClient


@pytest.mark.asyncio
async def test_create_user(client: AsyncClient):
    response = await client.post("/api/v1/users", json={
        "name": "Alice",
        "email": "alice@test.com",
        "password": "SecurePass123!",
        "confirm_password": "SecurePass123!",
    })
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Alice"
    assert data["email"] == "alice@test.com"
    assert "id" in data
    assert "password" not in data


@pytest.mark.asyncio
async def test_create_user_duplicate_email(client: AsyncClient):
    payload = {
        "name": "Alice",
        "email": "duplicate@test.com",
        "password": "SecurePass123!",
        "confirm_password": "SecurePass123!",
    }
    await client.post("/api/v1/users", json=payload)
    response = await client.post("/api/v1/users", json=payload)
    assert response.status_code == 400
    assert "email" in response.json()["detail"].lower()


@pytest.mark.asyncio
async def test_create_user_invalid_password(client: AsyncClient):
    response = await client.post("/api/v1/users", json={
        "name": "Bob",
        "email": "bob@test.com",
        "password": "pass",
        "confirm_password": "pass",
    })
    assert response.status_code == 422


@pytest.mark.asyncio
async def test_get_user_not_found(client: AsyncClient):
    response = await client.get("/api/v1/users/99999")
    assert response.status_code == 404
```

---

## Authenticated Tests

```python
# tests/conftest.py (additions)
@pytest_asyncio.fixture
async def user_token(client: AsyncClient):
    """Create a user and return auth token."""
    await client.post("/api/v1/users", json={
        "name": "Test User",
        "email": "testuser@test.com",
        "password": "TestPass123!",
        "confirm_password": "TestPass123!",
    })
    response = await client.post("/api/v1/auth/login", data={
        "username": "testuser@test.com",
        "password": "TestPass123!",
    })
    return response.json()["access_token"]


@pytest_asyncio.fixture
async def auth_headers(user_token: str) -> dict:
    return {"Authorization": f"Bearer {user_token}"}


# tests/test_protected.py
@pytest.mark.asyncio
async def test_get_me_authenticated(client: AsyncClient, auth_headers: dict):
    response = await client.get("/api/v1/auth/me", headers=auth_headers)
    assert response.status_code == 200
    assert response.json()["email"] == "testuser@test.com"


@pytest.mark.asyncio
async def test_get_me_unauthenticated(client: AsyncClient):
    response = await client.get("/api/v1/auth/me")
    assert response.status_code == 401
```

---

## Factory Boy (Test Data)

```python
# tests/factories.py
import factory
from factory.alchemy import SQLAlchemyModelFactory
from app.models.user import User
from app.security import hash_password

class UserFactory(SQLAlchemyModelFactory):
    class Meta:
        model = User
        sqlalchemy_session_persistence = "commit"

    name = factory.Faker("name")
    email = factory.Faker("email")
    hashed_password = factory.LazyFunction(lambda: hash_password("TestPass123!"))
    is_active = True
    role = "user"


# Usage in tests
@pytest.mark.asyncio
async def test_list_users(client, db_session, auth_headers):
    UserFactory._meta.sqlalchemy_session = db_session
    UserFactory.create_batch(5)

    response = await client.get("/api/v1/users", headers=auth_headers)
    assert response.status_code == 200
    assert len(response.json()["items"]) >= 5
```

---

## Mocking External Services

```python
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_create_user_sends_email(client: AsyncClient):
    with patch("app.tasks.email.send_welcome_email") as mock_email:
        response = await client.post("/api/v1/users", json={...})
        assert response.status_code == 201
        mock_email.delay.assert_called_once()


@pytest.mark.asyncio
async def test_payment_processing(client: AsyncClient, auth_headers):
    with patch("app.services.payment.stripe") as mock_stripe:
        mock_stripe.PaymentIntent.create = AsyncMock(
            return_value={"id": "pi_test123", "status": "succeeded"}
        )
        response = await client.post(
            "/api/v1/orders",
            json={"amount": 100},
            headers=auth_headers,
        )
        assert response.status_code == 201
```

---

## Coverage

```bash
# Run with coverage
pytest --cov=app --cov-report=html --cov-report=term

# View report
open htmlcov/index.html
```

---

## Next Steps
→ `11_ERROR_HANDLING.md` — Structured error handling
