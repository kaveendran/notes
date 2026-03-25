# 06 — SQLAlchemy: Performance & Optimization

## Indexing Strategy

```python
from sqlalchemy import Index
from sqlalchemy.dialects.postgresql import GIN, TSVECTOR

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), index=True)        # Single column index
    name: Mapped[str] = mapped_column(String(100))
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

    __table_args__ = (
        # Composite index — useful when you often filter by both
        Index("ix_users_name_active", "name", "is_active"),

        # Partial index — only index active users (smaller, faster)
        Index("ix_users_email_active", "email", postgresql_where=text("is_active = TRUE")),

        # GIN index for JSONB columns (full-text search in JSON)
        Index("ix_users_metadata_gin", "metadata_", postgresql_using="gin"),

        # Full-text search index
        Index(
            "ix_users_search",
            func.to_tsvector("english", text("name || ' ' || coalesce(bio, '')")),
            postgresql_using="gin",
        ),
    )
```

---

## Identifying N+1 Queries

```python
# Enable SQL logging in dev
engine = create_async_engine(DATABASE_URL, echo=True)

# OR: Use sqlalchemy-utils query counter
# You'll see repeated "SELECT FROM posts WHERE author_id = ?" in logs
```

```python
# Detect N+1 with middleware
class QueryCountMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # Reset counter
        request.state.query_count = 0
        response = await call_next(request)
        count = request.state.query_count
        if count > 10:
            logger.warning(f"N+1 suspected: {count} queries on {request.url.path}")
        response.headers["X-Query-Count"] = str(count)
        return response
```

---

## Query Optimization Patterns

```python
# 1. Only select needed columns
result = await session.execute(
    select(User.id, User.name, User.email)   # NOT select(User)
    .where(User.is_active == True)
)

# 2. Use exists() instead of count()
has_posts = await session.execute(
    select(
        exists().where(Post.author_id == user_id)
    )
)

# 3. Avoid loading large collections for counting
post_count = await session.execute(
    select(func.count(Post.id)).where(Post.author_id == user_id)
)

# 4. Deferred loading for heavy columns
from sqlalchemy.orm import defer, undefer

result = await session.execute(
    select(Post)
    .options(defer(Post.content))   # Don't load large text unless needed
    .where(Post.author_id == user_id)
)

# 5. Cursor-based pagination (faster than OFFSET for large tables)
# OFFSET approach (slow on large offsets):
select(Post).offset(1000000).limit(20)   # Must skip 1M rows!

# Cursor approach (fast):
select(Post).where(Post.id > last_seen_id).limit(20)
```

---

## Connection Pool Monitoring

```python
@app.get("/metrics/db", include_in_schema=False)
async def db_metrics():
    pool = engine.pool
    return {
        "pool_size": pool.size(),
        "checked_in": pool.checkedin(),
        "checked_out": pool.checkedout(),
        "overflow": pool.overflow(),
    }
```

---

## Explain Analyze (PostgreSQL)

```python
async def explain_query(session: AsyncSession, query):
    """Show query execution plan."""
    result = await session.execute(
        text(f"EXPLAIN ANALYZE {query}"),
    )
    for row in result:
        print(row[0])


# Usage
await explain_query(
    session,
    "SELECT * FROM users WHERE email LIKE '%alice%'"
)
# Reveals if index is being used, seq scans, etc.
```

---

## Read Replicas

```python
# Separate read and write engines
write_engine = create_async_engine(PRIMARY_DB_URL)
read_engine = create_async_engine(REPLICA_DB_URL)

WriteSession = async_sessionmaker(write_engine)
ReadSession = async_sessionmaker(read_engine)


async def get_read_db():
    """Use for SELECT queries — hits replica."""
    async with ReadSession() as session:
        yield session


async def get_write_db():
    """Use for INSERT/UPDATE/DELETE — hits primary."""
    async with WriteSession() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

---

## Next Steps
Completed SQLAlchemy! Now master migrations:
→ `../ALEMBIC/01_INTRO.md`
