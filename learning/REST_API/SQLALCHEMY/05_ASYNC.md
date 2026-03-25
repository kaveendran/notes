# 05 — SQLAlchemy: Async Patterns & Gotchas

## Key Async Rules

1. **Never use `session.query()` in async context** — use `select()` + `execute()`
2. **Never access lazy relationships in async context** — always use `selectinload`/`joinedload`
3. **Session is not thread-safe** — one session per request
4. **`expire_on_commit=False`** — otherwise objects become "expired" after commit

---

## Async Session Context Manager

```python
# Correct pattern — session per operation
async def get_user(user_id: int) -> User | None:
    async with AsyncSessionLocal() as session:
        return await session.get(User, user_id)


# In FastAPI — session per request via dependency
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

---

## Async Relationship Access — Common Mistakes

```python
# ❌ WRONG: Lazy loading doesn't work in async context
user = await session.get(User, 1)
posts = user.posts   # MissingGreenlet error!

# ✅ CORRECT: Explicit loading
result = await session.execute(
    select(User).options(selectinload(User.posts)).where(User.id == 1)
)
user = result.scalar_one()
posts = user.posts   # Already loaded

# ✅ OR: Load after the fact with async_object_session
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectin_polymorphic

user = await session.get(User, 1)
await session.refresh(user, ["posts"])   # Explicit refresh
posts = user.posts
```

---

## Parallel Async Queries

```python
import asyncio

async def get_dashboard(db: AsyncSession, user_id: int):
    # Run all queries in parallel!
    users_q = db.execute(select(func.count(User.id)))
    posts_q = db.execute(select(func.count(Post.id)).where(Post.author_id == user_id))
    recent_q = db.execute(
        select(Post).where(Post.author_id == user_id).order_by(Post.created_at.desc()).limit(5)
    )

    total_users, total_posts, recent = await asyncio.gather(
        users_q, posts_q, recent_q
    )

    return {
        "total_users": total_users.scalar_one(),
        "your_posts": total_posts.scalar_one(),
        "recent_posts": recent.scalars().all(),
    }
```

---

## Async Context Manager for Transactions

```python
async def transfer_funds(from_id: int, to_id: int, amount: Decimal, db: AsyncSession):
    async with db.begin_nested():  # Savepoint
        from_account = await db.get(Account, from_id)
        to_account = await db.get(Account, to_id)

        if from_account.balance < amount:
            raise InsufficientFundsError()

        from_account.balance -= amount
        to_account.balance += amount
        await db.flush()

        # Log transaction
        db.add(Transaction(
            from_id=from_id, to_id=to_id, amount=amount
        ))
```

---

## Bulk Operations (Performance)

```python
# Bulk insert — bypasses ORM events but fastest
await session.execute(
    insert(User),
    [{"name": f"User {i}", "email": f"user{i}@example.com"} for i in range(1000)]
)

# Bulk update
await session.execute(
    update(User)
    .where(User.role == "user")
    .values(credits=User.credits + 10)
)

# execute_many (for DML with varying params)
await session.execute(
    insert(Post).values(title=bindparam("title"), content=bindparam("content")),
    [{"title": f"Post {i}", "content": f"Content {i}"} for i in range(100)]
)
```

---

## Working with Raw SQL

```python
from sqlalchemy import text

# Raw query
result = await session.execute(
    text("""
        SELECT u.id, u.name, COUNT(p.id) as post_count
        FROM users u
        LEFT JOIN posts p ON p.author_id = u.id
        WHERE u.is_active = :active
        GROUP BY u.id, u.name
        ORDER BY post_count DESC
        LIMIT :limit
    """),
    {"active": True, "limit": 10}
)

for row in result:
    print(row.id, row.name, row.post_count)
```

---

## Next Steps
→ `06_PERFORMANCE.md` — Indexes, N+1, query optimization
