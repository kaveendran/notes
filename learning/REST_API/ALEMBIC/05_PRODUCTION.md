# 05 — Alembic: Production Migration Patterns

## The Golden Rules

1. **Never edit a migration that has been run in production**
2. **Always write a `downgrade()` function**
3. **Make migrations backward-compatible when possible**
4. **Test migrations in staging before production**
5. **Run migrations before deploying new code**

---

## Zero-Downtime Migration Strategy

### Adding a new column (safe)
```python
# ✅ Safe — existing code ignores new column, new code uses it
def upgrade():
    op.add_column('users', sa.Column('bio', sa.Text(), nullable=True))
```

### Adding a NOT NULL column (dangerous → safe approach)
```python
# ❌ DANGEROUS: breaks existing app immediately
def upgrade():
    op.add_column('users', sa.Column('status', sa.String(20), nullable=False))

# ✅ SAFE: 3-step deployment
# Migration 1: Add nullable column
def upgrade():
    op.add_column('users', sa.Column('status', sa.String(20), nullable=True))

# Deploy code that writes 'status' on create/update

# Migration 2: Backfill + make NOT NULL
def upgrade():
    op.execute("UPDATE users SET status = 'active' WHERE status IS NULL")
    op.alter_column('users', 'status', nullable=False)
```

### Renaming a column (dangerous → safe)
```python
# ❌ DANGEROUS: breaks code reading old column name
def upgrade():
    op.alter_column('users', 'full_name', new_column_name='name')

# ✅ SAFE: 3-phase approach
# Phase 1: Add new column (old column still works)
def upgrade():
    op.add_column('users', sa.Column('name', sa.String(100), nullable=True))
    op.execute("UPDATE users SET name = full_name")

# Deploy code that writes BOTH columns, reads new column
# Wait for all servers to deploy

# Phase 2: Make new column NOT NULL (if needed)
def upgrade():
    op.alter_column('users', 'name', nullable=False)

# Deploy code that only writes new column

# Phase 3: Drop old column
def upgrade():
    op.drop_column('users', 'full_name')
```

---

## Run Migrations in CI/CD

```yaml
# GitHub Actions
- name: Run migrations
  run: |
    alembic upgrade head
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

```python
# Or run from Python at startup (small apps)
# app/main.py
from alembic.config import Config
from alembic import command

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Run migrations on startup
    alembic_cfg = Config("alembic.ini")
    command.upgrade(alembic_cfg, "head")
    yield
```

---

## Generate SQL Script (Offline Mode)

When you can't run migrations directly on prod (compliance, DBAs):

```bash
# Generate SQL from current DB state to head
alembic upgrade head --sql > migration.sql

# From specific revision to head
alembic upgrade abc123:head --sql > migration.sql

# Review migration.sql, then DBA runs it manually
```

---

## Stamp Without Migrating

When you've manually created tables and want Alembic to start tracking:

```bash
# Tell Alembic "this DB is at head" without running migrations
alembic stamp head

# Or stamp to a specific revision
alembic stamp abc123
```

---

## Multiple Databases (Multi-Tenant)

```python
# Run same migration on multiple databases
import asyncio
from alembic.config import Config
from alembic import command

async def migrate_all_tenants():
    tenants = ["tenant1", "tenant2", "tenant3"]

    for tenant in tenants:
        db_url = f"postgresql://user:pass@host/{tenant}_db"
        cfg = Config("alembic.ini")
        cfg.set_main_option("sqlalchemy.url", db_url)
        command.upgrade(cfg, "head")
        print(f"Migrated {tenant}")

asyncio.run(migrate_all_tenants())
```

---

## Migration Checklist

```
Before creating:
  [ ] Understand what change you need
  [ ] Consider zero-downtime impact
  [ ] Plan rollback strategy

Creating:
  [ ] alembic revision --autogenerate -m "descriptive name"
  [ ] Review generated file carefully
  [ ] Add any missing manual SQL (renames, data transforms)
  [ ] Write/verify downgrade() function

Testing:
  [ ] Apply to local DB: alembic upgrade head
  [ ] Verify schema is correct
  [ ] Test downgrade: alembic downgrade -1
  [ ] Test upgrade again: alembic upgrade head
  [ ] Run all tests

Staging:
  [ ] Apply to staging DB
  [ ] Verify app works with new schema
  [ ] Test rollback on staging

Production:
  [ ] Backup database before migrating
  [ ] Apply migration (before or during deploy)
  [ ] Verify with alembic current
  [ ] Monitor application logs
```

---

## Backup Before Migration

```bash
#!/bin/bash
# pre-migrate.sh
set -e

DB_NAME="myapp_production"
BACKUP_FILE="backup_$(date +%Y%m%d_%H%M%S).sql"

echo "Creating backup: $BACKUP_FILE"
pg_dump $DATABASE_URL > $BACKUP_FILE
echo "Backup complete"

echo "Running migrations..."
alembic upgrade head
echo "Migration complete"

# If something went wrong:
# psql $DATABASE_URL < $BACKUP_FILE
```

---

## Congratulations on mastering Alembic!

Now build real projects:
→ `../PROJECTS/PROJECT_01_TODO_API.md`
