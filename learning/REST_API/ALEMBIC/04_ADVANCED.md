# 04 — Alembic: Advanced Migrations

## Data Migrations

Schema changes + data transformation in one migration:

```python
"""migrate user roles to enum table

Revision ID: xyz789
Revises: abc123
"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy import text

def upgrade() -> None:
    # 1. Create new roles table
    op.create_table('roles',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('name', sa.String(50), unique=True, nullable=False),
    )

    # 2. Insert default roles
    op.execute("""
        INSERT INTO roles (name) VALUES ('admin'), ('moderator'), ('user')
    """)

    # 3. Add role_id to users
    op.add_column('users', sa.Column('role_id', sa.Integer(), nullable=True))

    # 4. Populate role_id from existing role string
    op.execute("""
        UPDATE users u
        SET role_id = r.id
        FROM roles r
        WHERE r.name = u.role
    """)

    # 5. Make role_id NOT NULL and add FK
    op.alter_column('users', 'role_id', nullable=False)
    op.create_foreign_key('fk_users_role_id', 'users', 'roles', ['role_id'], ['id'])

    # 6. Drop old role column
    op.drop_column('users', 'role')


def downgrade() -> None:
    # Reverse: restore role string column
    op.add_column('users', sa.Column('role', sa.String(20), nullable=True))
    op.execute("""
        UPDATE users u
        SET role = r.name
        FROM roles r
        WHERE r.id = u.role_id
    """)
    op.alter_column('users', 'role', nullable=False)
    op.drop_constraint('fk_users_role_id', 'users')
    op.drop_column('users', 'role_id')
    op.drop_table('roles')
```

---

## Using ORM in Data Migrations (Careful!)

```python
# Use lightweight ORM tables, NOT your actual model classes
# (Models may change in future, breaking old migrations)

from sqlalchemy import Table, MetaData, Column, Integer, String

def upgrade() -> None:
    bind = op.get_bind()
    meta = MetaData()

    users = Table('users', meta,
        Column('id', Integer, primary_key=True),
        Column('name', String),
        Column('email', String),
    )
    meta.reflect(bind=bind, only=['users'])

    # Iterate and update
    connection = op.get_bind()
    for user in connection.execute(users.select()):
        connection.execute(
            users.update()
            .where(users.c.id == user.id)
            .values(name=user.name.strip().title())
        )
```

---

## Batch Operations (SQLite)

SQLite doesn't support ALTER TABLE for most changes. Use `batch_alter_table`:

```python
def upgrade() -> None:
    with op.batch_alter_table('users') as batch_op:
        batch_op.add_column(sa.Column('bio', sa.Text(), nullable=True))
        batch_op.alter_column('name', nullable=False)
        batch_op.drop_column('old_field')
        batch_op.create_index('ix_users_name', ['name'])
```

---

## Migration Branches

When two developers create migrations from the same head:

```
abc123 (add users) → dev1: xyz111 (add posts)
                   → dev2: xyz222 (add categories)
```

```bash
# Show branches
alembic heads
# abc123def456 (head)
# xyz111aaa111 (head)
# You now have two heads — problem!

# Merge branches
alembic merge -m "merge dev1 and dev2" xyz111aaa111 xyz222bbb222

# Creates: merge_xyz111_xyz222.py with two parents
alembic upgrade head   # Now works
```

---

## Conditional Migrations (Multi-DB)

```python
from alembic import op
from sqlalchemy.engine import dialect_name

def upgrade() -> None:
    dialect = op.get_bind().dialect.name

    if dialect == "postgresql":
        # PostgreSQL-specific
        op.execute("CREATE INDEX CONCURRENTLY ix_posts_content ON posts USING gin(to_tsvector('english', content))")
    elif dialect == "sqlite":
        # SQLite fallback
        op.create_index('ix_posts_content', 'posts', ['content'])
    elif dialect == "mysql":
        op.execute("ALTER TABLE posts ADD FULLTEXT INDEX ix_posts_content (content)")
```

---

## Testing Migrations

```python
# tests/test_migrations.py
import pytest
from alembic.config import Config
from alembic import command
from sqlalchemy import create_engine, text

TEST_DB_URL = "sqlite:///./test_migrations.db"


def test_upgrade_and_downgrade():
    alembic_cfg = Config("alembic.ini")
    alembic_cfg.set_main_option("sqlalchemy.url", TEST_DB_URL)

    # Apply all migrations
    command.upgrade(alembic_cfg, "head")

    engine = create_engine(TEST_DB_URL)
    with engine.connect() as conn:
        # Verify tables exist
        result = conn.execute(text("SELECT name FROM sqlite_master WHERE type='table'"))
        tables = {row[0] for row in result}
        assert "users" in tables
        assert "posts" in tables

    # Test downgrade (rollback all)
    command.downgrade(alembic_cfg, "base")

    with engine.connect() as conn:
        result = conn.execute(text("SELECT name FROM sqlite_master WHERE type='table'"))
        tables = {row[0] for row in result}
        assert "users" not in tables

    engine.dispose()
```

---

## Custom env.py Tricks

```python
# Include only specific schemas
def include_object(object, name, type_, reflected, compare_to):
    if type_ == "table":
        return name not in ["ignored_table", "legacy_table"]
    return True

context.configure(
    ...
    include_object=include_object,
    include_schemas=True,
)

# Render custom types
def render_item(type_, obj, autogen_context):
    if type_ == "type" and isinstance(obj, MyCustomType):
        return "sa.String()"
    return False

context.configure(
    ...
    render_item=render_item,
)
```

---

## Next Steps
→ `05_PRODUCTION.md` — Production migration strategies
