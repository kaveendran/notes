# 01 — Alembic: Introduction & Why Migrations

## What is Alembic?

Alembic is a **database migration tool** for SQLAlchemy. It tracks changes to your database schema over time — like Git, but for your database.

```
Initial Schema → Migration 001 → Migration 002 → Migration 003
   (empty)         (add users)    (add posts)    (add index)
                      ↑
              Current production state
```

---

## Why Not Just `Base.metadata.create_all()`?

| | `create_all()` | Alembic |
|-|----------------|---------|
| Creates tables | Yes | Yes |
| Updates tables | No | Yes |
| Adds/removes columns | No | Yes |
| Tracks history | No | Yes |
| Rollback changes | No | Yes |
| Team collaboration | No | Yes |
| Production safe | No | Yes |

> `create_all()` is for dev only. **Alembic is for production.**

---

## Core Concepts

| Term | Meaning |
|------|---------|
| **Migration** | A Python script describing a schema change (up + down) |
| **Revision** | Unique ID for each migration |
| **Head** | The latest migration |
| **Upgrade** | Apply migration (forward) |
| **Downgrade** | Revert migration (backward) |
| **autogenerate** | Alembic detects model changes and writes migration for you |

---

## Migration File Structure

```python
# alembic/versions/abc123_add_users_table.py
"""add users table

Revision ID: abc123def456
Revises:           ← (nothing — this is the first migration)
Create Date: 2024-01-15
"""
from alembic import op
import sqlalchemy as sa

revision = 'abc123def456'
down_revision = None   # Previous revision
branch_labels = None
depends_on = None


def upgrade() -> None:
    """Apply migration — runs on `alembic upgrade`."""
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('name', sa.String(100), nullable=False),
        sa.Column('email', sa.String(255), nullable=False, unique=True),
        sa.Column('created_at', sa.DateTime(), server_default=sa.func.now()),
    )


def downgrade() -> None:
    """Revert migration — runs on `alembic downgrade`."""
    op.drop_table('users')
```

---

## Migration Chain

```
None → abc123 → def456 → ghi789 (HEAD)
         ↑         ↑         ↑
      add users  add posts  add index
```

Each migration knows its `down_revision` — forming a linked list.

---

## Alembic Operations Reference

```python
from alembic import op
import sqlalchemy as sa

# Tables
op.create_table(...)
op.drop_table('tablename')
op.rename_table('old', 'new')

# Columns
op.add_column('tablename', sa.Column('colname', sa.String(100)))
op.drop_column('tablename', 'colname')
op.alter_column('tablename', 'colname', nullable=False, new_column_name='newname')

# Indexes
op.create_index('ix_name', 'tablename', ['col1', 'col2'])
op.drop_index('ix_name', 'tablename')

# Constraints
op.create_unique_constraint('uq_name', 'tablename', ['col'])
op.drop_constraint('uq_name', 'tablename')
op.create_foreign_key('fk_name', 'source', 'target', ['source_col'], ['target_col'])
op.drop_constraint('fk_name', 'source')

# Execute raw SQL
op.execute("UPDATE users SET role = 'user' WHERE role IS NULL")
```

---

## Next Steps
→ `02_SETUP.md` — Configure Alembic in your project
