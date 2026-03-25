# 03 — SQLAlchemy 2.0: Queries & Sessions

## Select Patterns

```python
from sqlalchemy import select, and_, or_, not_, func, desc, asc, case
from sqlalchemy.orm import selectinload

# Basic select
result = await session.execute(select(User))
users = result.scalars().all()                  # list[User]
user = result.scalar_one_or_none()              # User | None
user = result.scalar_one()                      # User (raises if 0 or >1)

# Get by primary key (fastest)
user = await session.get(User, user_id)         # User | None

# WHERE conditions
result = await session.execute(
    select(User)
    .where(User.is_active == True)
    .where(User.role == "admin")
)

# AND / OR
result = await session.execute(
    select(User).where(
        and_(
            User.is_active == True,
            or_(
                User.role == "admin",
                User.role == "moderator",
            )
        )
    )
)

# IN / NOT IN
result = await session.execute(
    select(User).where(User.id.in_([1, 2, 3]))
)

# LIKE / ILIKE (case-insensitive)
result = await session.execute(
    select(User).where(User.name.ilike("%alice%"))
)

# NULL checks
result = await session.execute(
    select(User).where(User.avatar_url.is_(None))
)
result = await session.execute(
    select(User).where(User.bio.is_not(None))
)

# Ordering
result = await session.execute(
    select(User)
    .order_by(User.created_at.desc(), User.name.asc())
)

# Pagination
result = await session.execute(
    select(User)
    .order_by(User.id)
    .offset(offset)
    .limit(limit)
)

# Distinct
result = await session.execute(
    select(User.role).distinct()
)
roles = result.scalars().all()
```

---

## Aggregates & Group By

```python
from sqlalchemy import func, label

# Count
result = await session.execute(select(func.count(User.id)))
total = result.scalar_one()

# Count with filter
result = await session.execute(
    select(func.count(User.id)).where(User.is_active == True)
)

# Group by with aggregate
result = await session.execute(
    select(
        User.role,
        func.count(User.id).label("count"),
        func.max(User.created_at).label("latest"),
    )
    .group_by(User.role)
    .having(func.count(User.id) > 5)
    .order_by(desc("count"))
)

for row in result:
    print(row.role, row.count, row.latest)


# Sum, avg, min, max
result = await session.execute(
    select(
        func.sum(Order.total).label("revenue"),
        func.avg(Order.total).label("avg_order"),
        func.min(Order.total).label("min_order"),
        func.max(Order.total).label("max_order"),
    )
)
```

---

## Joins

```python
# Inner join
result = await session.execute(
    select(Post, User)
    .join(User, Post.author_id == User.id)
    .where(User.is_active == True)
)
for post, user in result:
    print(post.title, user.name)

# Left outer join
result = await session.execute(
    select(User, func.count(Post.id).label("post_count"))
    .outerjoin(Post, User.id == Post.author_id)
    .group_by(User.id)
    .order_by(desc("post_count"))
)

# Join with relationship (simpler)
result = await session.execute(
    select(Post)
    .join(Post.author)
    .where(User.role == "admin")
)
```

---

## Subqueries & CTEs

```python
from sqlalchemy import exists

# Subquery
active_user_ids = select(User.id).where(User.is_active == True).scalar_subquery()
result = await session.execute(
    select(Post).where(Post.author_id.in_(active_user_ids))
)

# EXISTS
result = await session.execute(
    select(User).where(
        exists(
            select(Post.id).where(Post.author_id == User.id)
        )
    )
)

# CTE (Common Table Expression)
from sqlalchemy import CTE

recent_users = (
    select(User.id, User.name)
    .where(User.created_at > datetime.now() - timedelta(days=30))
    .cte("recent_users")
)

result = await session.execute(
    select(Post)
    .join(recent_users, Post.author_id == recent_users.c.id)
)
```

---

## Insert, Update, Delete

```python
from sqlalchemy import insert, update, delete

# INSERT single
user = User(name="Alice", email="alice@example.com")
session.add(user)
await session.flush()   # Get generated ID without commit
print(user.id)          # Available after flush

# INSERT multiple
session.add_all([
    User(name="Bob", email="bob@example.com"),
    User(name="Carol", email="carol@example.com"),
])

# Bulk INSERT (fastest, bypasses ORM)
await session.execute(
    insert(User),
    [
        {"name": "Dave", "email": "dave@example.com"},
        {"name": "Eve", "email": "eve@example.com"},
    ]
)

# UPDATE single
user.name = "New Name"
await session.flush()   # Marks as dirty, sends UPDATE on next flush

# Bulk UPDATE
await session.execute(
    update(User)
    .where(User.created_at < cutoff_date)
    .values(is_active=False)
)

# UPDATE returning
result = await session.execute(
    update(User)
    .where(User.id == user_id)
    .values(name="Updated")
    .returning(User)
)
updated_user = result.scalar_one()

# DELETE
await session.delete(user)

# Bulk DELETE
await session.execute(
    delete(Post).where(Post.author_id == user_id)
)

# UPSERT (PostgreSQL)
from sqlalchemy.dialects.postgresql import insert as pg_insert

await session.execute(
    pg_insert(User)
    .values(email="alice@example.com", name="Alice")
    .on_conflict_do_update(
        index_elements=["email"],
        set_={"name": "Alice Updated", "updated_at": func.now()}
    )
)
```

---

## Transaction Management

```python
# Method 1: Auto-commit via session context
async with AsyncSessionLocal() as session:
    session.add(user)
    # commit() called automatically on __aexit__

# Method 2: Explicit transaction
async with AsyncSessionLocal() as session:
    async with session.begin():
        session.add(user)
        await session.execute(update(Account).values(balance=balance - amount))
        # Commits at end of begin() block, rolls back on exception

# Method 3: Manual savepoints (nested transactions)
async with session.begin_nested():
    # This savepoint rolls back independently
    session.add(risky_operation)

# Method 4: Execute in transaction
async with engine.begin() as conn:
    await conn.execute(insert(User).values(...))
    await conn.execute(update(Profile).values(...))
    # Both committed or both rolled back
```

---

## Next Steps
→ `04_RELATIONSHIPS.md` — Deep relationship patterns
