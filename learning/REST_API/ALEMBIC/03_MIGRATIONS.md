# 03 — Alembic: Creating & Running Migrations

## The Workflow

```
1. Change your SQLAlchemy model
2. alembic revision --autogenerate -m "describe change"
3. Review the generated migration file
4. alembic upgrade head
```

---

## Step 1: Auto-generate Migration

```bash
# Generate migration by comparing models to DB
alembic revision --autogenerate -m "add users table"

# Output: Generating alembic/versions/20240115_1030_abc123_add_users_table.py

# Manual migration (blank template)
alembic revision -m "populate default roles"
```

---
## Step 2: Review the Generated File

**Always review before running!** Alembic can miss things.

```python
# alembic/versions/20240115_1030_abc123_add_users_table.py
"""add users table

Revision ID: abc123def456
Revises:
Create Date: 2024-01-15 10:30:00
"""
from alembic import op
import sqlalchemy as sa

revision = 'abc123def456'
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.create_table('users',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(length=100), nullable=False),
        sa.Column('email', sa.String(length=255), nullable=False),
        sa.Column('is_active', sa.Boolean(), nullable=False),
        sa.Column('created_at', sa.DateTime(), server_default=sa.text('now()'), nullable=False),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('email', name='uq_users_email'),
    )
    op.create_index('ix_users_email', 'users', ['email'])


def downgrade() -> None:
    op.drop_index('ix_users_email', 'users')
    op.drop_table('users')
```

---

## Step 3: Run Migrations

```bash
# Apply all pending migrations
alembic upgrade head

# Apply N migrations forward
alembic upgrade +1
alembic upgrade +2

# Apply to specific revision
alembic upgrade abc123def456

# Rollback one migration
alembic downgrade -1

# Rollback all the way
alembic downgrade base

# See current state
alembic current

# See full history
alembic history --verbose

# See pending migrations
alembic history -r current:head
```

---

## Common Schema Changes

### Add a column
```python
# After adding to model, autogenerate picks this up
def upgrade() -> None:
    op.add_column('users', sa.Column('bio', sa.Text(), nullable=True))

def downgrade() -> None:
    op.drop_column('users', 'bio')
```

### Add NOT NULL column (safe way)
```python
def upgrade() -> None:
    # Step 1: Add nullable with default
    op.add_column('users',
        sa.Column('role', sa.String(20), nullable=True)
    )
    # Step 2: Fill existing rows
    op.execute("UPDATE users SET role = 'user' WHERE role IS NULL")
    # Step 3: Make NOT NULL
    op.alter_column('users', 'role', nullable=False)

def downgrade() -> None:
    op.drop_column('users', 'role')
```

### Rename a column (NOT auto-detected!)
```python
def upgrade() -> None:
    op.alter_column('users', 'full_name', new_column_name='name')

def downgrade() -> None:
    op.alter_column('users', 'name', new_column_name='full_name')
```

### Change column type
```python
def upgrade() -> None:
    op.alter_column(
        'users', 'age',
        existing_type=sa.Integer(),
        type_=sa.SmallInteger(),
        existing_nullable=True,
    )

def downgrade() -> None:
    op.alter_column(
        'users', 'age',
        existing_type=sa.SmallInteger(),
        type_=sa.Integer(),
        existing_nullable=True,
    )
```

### Add foreign key
```python
def upgrade() -> None:
    op.add_column('posts',
        sa.Column('category_id', sa.Integer(), nullable=True)
    )
    op.create_foreign_key(
        'fk_posts_category_id_categories',
        'posts', 'categories',
        ['category_id'], ['id'],
        ondelete='SET NULL',
    )

def downgrade() -> None:
    op.drop_constraint('fk_posts_category_id_categories', 'posts')
    op.drop_column('posts', 'category_id')
```

---

## Alembic CLI Cheat Sheet

```bash
alembic init alembic                      # Initialize
alembic revision -m "message"            # Manual migration
alembic revision --autogenerate -m "msg" # Auto-detect changes
alembic upgrade head                     # Apply all pending
alembic upgrade +1                       # Apply 1 migration
alembic downgrade -1                     # Revert 1 migration
alembic downgrade base                   # Revert all
alembic current                          # Show current revision
alembic history                          # Show all migrations
alembic history --verbose               # Full details
alembic show <revision>                  # Show specific migration
alembic heads                            # Show head revisions
alembic merge -m "msg" rev1 rev2        # Merge branches
alembic stamp head                       # Mark DB as at head (no SQL)
alembic check                            # Check for pending changes
```

---

## What Autogenerate Detects vs Misses

**Detects:**
- Table additions/removals
- Column additions/removals
- Column type changes
- Nullable changes
- Unique constraint changes
- Index changes
- FK constraint additions/removals

**Does NOT detect:**
- Table/column renames
- Stored procedures / triggers
- Custom types
- Data changes
- `CHECK` constraints (by default)
- Sequences

---
## Next Steps
→ `04_ADVANCED.md` — Data migrations, branches, and complex scenarios
