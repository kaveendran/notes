# Project 02 — Blog API (Relationships + Auth)

## Goal
Build a full-featured blog API. Master complex relationships, advanced auth patterns, image uploads, caching, and pagination.

## What You'll Practice
- Complex SQLAlchemy relationships (M2M, self-ref)
- Nested Pydantic schemas
- Role-based access control (RBAC)
- Image uploads to S3
- Redis caching
- Full-text search
- Advanced filtering + pagination
- Celery background tasks (notification emails)

---

## Data Models

```
User
├── posts (One-to-Many)
├── comments (One-to-Many)
├── following (Self-ref M2M)
└── liked_posts (M2M via PostLike)

Post
├── author (User)
├── category (Category)
├── tags (M2M via PostTag)
├── comments (One-to-Many, nested)
├── likes (One-to-Many via PostLike)
└── views (int)

Comment
├── author (User)
├── post (Post)
└── parent_comment (self-ref for replies)

Category
└── posts (One-to-Many)

Tag
└── posts (M2M via PostTag)
```

---

## Migrations Plan

```
001_create_users
002_create_categories
003_create_posts
004_create_tags
005_create_post_tags_junction
006_create_comments
007_create_post_likes
008_create_followers
009_add_post_full_text_search_index
010_add_post_views_counter
```

---

## Key Endpoints

```
Auth:
  POST /auth/register
  POST /auth/login
  POST /auth/logout
  GET  /auth/me
  PATCH /auth/me
  POST /auth/me/avatar

Users:
  GET /users/{username}          (public profile)
  POST /users/{username}/follow
  DELETE /users/{username}/follow
  GET /users/{username}/followers
  GET /users/{username}/following

Posts:
  GET    /posts                  ?page=1&size=20&category=tech&tag=python&author=alice
  POST   /posts
  GET    /posts/{slug}
  PATCH  /posts/{slug}
  DELETE /posts/{slug}
  POST   /posts/{slug}/publish
  POST   /posts/{slug}/like
  DELETE /posts/{slug}/like
  GET    /posts/{slug}/comments
  POST   /posts/{slug}/comments
  GET    /posts/search?q=fastapi

Categories:
  GET  /categories
  POST /categories               (admin only)

Tags:
  GET /tags
  GET /tags/{name}/posts
```

---

## Key Implementation Notes

### Slug Generation
```python
import re
from datetime import datetime

def generate_slug(title: str) -> str:
    slug = re.sub(r'[^\w\s-]', '', title.lower())
    slug = re.sub(r'[\s_-]+', '-', slug)
    slug = slug.strip('-')
    return f"{slug}-{int(datetime.now().timestamp())}"
```

### Post with nested author + tags
```python
class PostResponse(BaseModel):
    id: int
    title: str
    slug: str
    content: str
    published: bool
    views: int
    like_count: int
    author: UserPublic           # Nested
    category: CategoryResponse   # Nested
    tags: list[TagResponse]      # Nested list
    created_at: datetime
    model_config = {"from_attributes": True}
```

### Caching popular posts
```python
@cached(ttl=300, prefix="posts")
async def get_popular_posts(limit: int = 10) -> list[Post]:
    return await post_repo.get_most_viewed(limit)
```

### Email notification on follow
```python
@celery_app.task
def notify_new_follower(user_id: int, follower_id: int):
    user = get_user(user_id)
    follower = get_user(follower_id)
    email_client.send(
        to=user.email,
        subject=f"{follower.name} started following you",
        template="new_follower",
    )
```

---

## Migrations Deep Dive Practice

```bash
# After building models, practice:

# 1. Generate initial migrations
alembic revision --autogenerate -m "initial schema"

# 2. Add a column safely (2-step)
alembic revision -m "add post_views column"
# Migration: add nullable, then backfill, then NOT NULL

# 3. Add full-text search index
alembic revision -m "add fts index to posts"
# Migration: CREATE INDEX CONCURRENTLY ... USING gin(to_tsvector(...))

# 4. Data migration: generate slugs for existing posts
alembic revision -m "populate post slugs"
# Migration: UPDATE posts SET slug = ... WHERE slug IS NULL
```

---

## Stretch Goals
- [ ] RSS feed endpoint
- [ ] Newsletter subscription
- [ ] Draft → Published workflow
- [ ] Post revision history
- [ ] Comment moderation queue
- [ ] Markdown → HTML rendering
- [ ] Related posts algorithm
- [ ] Sitemap generation
