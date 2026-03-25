# Backend Development Mastery

## Stack Covered
- **FastAPI** — modern async Python web framework
- **SQLAlchemy 2.0** — Python ORM (sync + async)
- **Alembic** — database migration tool
- **PostgreSQL** — production database
- **Pydantic v2** — data validation
- **JWT + OAuth2** — authentication
- **Redis** — caching & sessions
- **Celery** — background task processing

---
## Learning Path

```
Phase 1 — FastAPI Foundations        (2–3 weeks)
Phase 2 — Database & SQLAlchemy      (2 weeks)
Phase 3 — Alembic Migrations         (1 week)
Phase 4 — Auth & Security            (1–2 weeks)
Phase 5 — Advanced FastAPI Patterns  (2 weeks)
Phase 6 — Production Projects        (ongoing)
```

---

## Curriculum Map

### FastAPI
| #   | Topic                     | File                                  |
| --- | ------------------------- | ------------------------------------- |
| 01  | Intro & Why FastAPI       | `FAST_API/01_INTRO.md`                |
| 02  | Routing & Path Operations | `FAST_API/02_ROUTING.md`              |
| 03  | Request & Response Models | `FAST_API/03_REQUEST_RESPONSE.md`     |
| 04  | Dependency Injection      | `FAST_API/04_DEPENDENCY_INJECTION.md` |
| 05  | Authentication & JWT      | `FAST_API/05_AUTHENTICATION.md`       |
| 06  | Database Integration      | `FAST_API/06_DATABASE.md`             |
| 07  | Async Programming         | `FAST_API/07_ASYNC.md`                |
| 08  | Middleware                | `FAST_API/08_MIDDLEWARE.md`           |
| 09  | Background Tasks & Celery | `FAST_API/09_BACKGROUND_TASKS.md`     |
| 10  | Testing                   | `FAST_API/10_TESTING.md`              |
| 11  | Error Handling            | `FAST_API/11_ERROR_HANDLING.md`       |
| 12  | WebSockets                | `FAST_API/12_WEBSOCKETS.md`           |
| 13  | File Uploads & Storage    | `FAST_API/13_FILE_UPLOADS.md`         |
| 14  | Advanced Patterns         | `FAST_API/14_ADVANCED_PATTERNS.md`    |
| 15  | Production & Deployment   | `FAST_API/15_PRODUCTION.md`           |

### SQLAlchemy 2.0
| #   | Topic                      | File                             |
| --- | -------------------------- | -------------------------------- |
| 01  | Core Concepts & Setup      | `SQLALCHEMY/01_INTRO.md`         |
| 02  | Models & Mapped Classes    | `SQLALCHEMY/02_MODELS.md`        |
| 03  | Queries & Sessions         | `SQLALCHEMY/03_QUERIES.md`       |
| 04  | Relationships              | `SQLALCHEMY/04_RELATIONSHIPS.md` |
| 05  | Async SQLAlchemy           | `SQLALCHEMY/05_ASYNC.md`         |
| 06  | Performance & Optimization | `SQLALCHEMY/06_PERFORMANCE.md`   |

### Alembic
| #   | Topic                  | File                       |
| --- | ---------------------- | -------------------------- |
| 01  | Intro & Why Migrations | `ALEMBIC/01_INTRO.md`      |
| 02  | Setup & Configuration  | `ALEMBIC/02_SETUP.md`      |
| 03  | Creating Migrations    | `ALEMBIC/03_MIGRATIONS.md` |
| 04  | Advanced Migrations    | `ALEMBIC/04_ADVANCED.md`   |
| 05  | Production Patterns    | `ALEMBIC/05_PRODUCTION.md` |

### API Design
| #   | Topic                   | File                               |
| --- | ----------------------- | ---------------------------------- |
| 01  | REST Principles         | `API_DESIGN/01_REST_PRINCIPLES.md` |
| 02  | Versioning              | `API_DESIGN/02_VERSIONING.md`      |
| 03  | Pagination & Filtering  | `API_DESIGN/03_PAGINATION.md`      |
| 04  | Error Standards         | `API_DESIGN/04_ERROR_STANDARDS.md` |
| 05  | Security Best Practices | `API_DESIGN/05_SECURITY.md`        |

### Projects
| #   | Project                         | File                                   |
| --- | ------------------------------- | -------------------------------------- |
| 01  | Todo API (Foundations)          | `PROJECTS/PROJECT_01_TODO_API.md`      |
| 02  | Blog API (Relationships + Auth) | `PROJECTS/PROJECT_02_BLOG_API.md`      |
| 03  | E-Commerce API (Full stack)     | `PROJECTS/PROJECT_03_ECOMMERCE_API.md` |
| 04  | Real-time Chat (WebSockets)     | `PROJECTS/PROJECT_04_REALTIME_CHAT.md` |

---

## Quick Start

```bash
# Create project
mkdir myapi && cd myapi
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install core stack
pip install fastapi uvicorn[standard] sqlalchemy alembic \
            asyncpg psycopg2-binary pydantic[email] \
            python-jose[cryptography] passlib[bcrypt] \
            python-multipart httpx pytest pytest-asyncio

# Run dev server
uvicorn main:app --reload
```

## Progress Tracker
- [ ] FastAPI Foundations complete
- [ ] SQLAlchemy integration working
- [ ] Alembic migrations mastered
- [ ] Authentication implemented
- [ ] Advanced patterns learned
- [ ] All 4 projects completed
--------
