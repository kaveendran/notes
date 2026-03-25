# 03 — Pagination, Filtering & Sorting

## Pagination Strategies

### Page-Based (Simple)
```
GET /posts?page=3&size=20
```

```python
@router.get("/posts", response_model=PaginatedResponse[PostResponse])
async def list_posts(
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=100)] = 20,
    db: DBSession = Depends(get_db),
):
    offset = (page - 1) * size
    posts = await post_repo.get_all(db, offset=offset, limit=size)
    total = await post_repo.count(db)
    return PaginatedResponse.create(posts, total, page, size)
```

### Cursor-Based (Best for Large Data)
```
GET /posts?cursor=eyJpZCI6MTAwfQ&size=20

Response:
{
  "items": [...],
  "next_cursor": "eyJpZCI6MTIwfQ",
  "has_more": true
}
```

```python
import base64
import json

def encode_cursor(data: dict) -> str:
    return base64.urlsafe_b64encode(json.dumps(data).encode()).decode()

def decode_cursor(cursor: str) -> dict:
    return json.loads(base64.urlsafe_b64decode(cursor.encode()))


@router.get("/posts")
async def list_posts_cursor(
    cursor: str | None = None,
    size: int = 20,
    db: DBSession = Depends(get_db),
):
    last_id = 0
    if cursor:
        last_id = decode_cursor(cursor)["id"]

    posts = await db.execute(
        select(Post)
        .where(Post.id > last_id)
        .order_by(Post.id)
        .limit(size + 1)    # Fetch one extra to check if more exist
    )
    items = list(posts.scalars().all())
    has_more = len(items) > size
    if has_more:
        items = items[:size]

    next_cursor = encode_cursor({"id": items[-1].id}) if has_more else None
    return {"items": items, "next_cursor": next_cursor, "has_more": has_more}
```

---

## Filtering

```python
from sqlalchemy import and_

@router.get("/posts")
async def list_posts(
    published: bool | None = None,
    author_id: int | None = None,
    category: str | None = None,
    created_after: datetime | None = None,
    created_before: datetime | None = None,
    db: DBSession = Depends(get_db),
):
    query = select(Post)
    filters = []

    if published is not None:
        filters.append(Post.published == published)
    if author_id:
        filters.append(Post.author_id == author_id)
    if category:
        filters.append(Post.category == category)
    if created_after:
        filters.append(Post.created_at >= created_after)
    if created_before:
        filters.append(Post.created_at <= created_before)

    if filters:
        query = query.where(and_(*filters))

    result = await db.execute(query)
    return result.scalars().all()
```

---

## Sorting

```python
SORTABLE_FIELDS = {
    "created_at": Post.created_at,
    "title": Post.title,
    "updated_at": Post.updated_at,
}

@router.get("/posts")
async def list_posts(
    sort_by: str = "created_at",
    sort_order: Literal["asc", "desc"] = "desc",
    db: DBSession = Depends(get_db),
):
    if sort_by not in SORTABLE_FIELDS:
        raise HTTPException(400, f"Cannot sort by '{sort_by}'")

    column = SORTABLE_FIELDS[sort_by]
    order = column.desc() if sort_order == "desc" else column.asc()

    result = await db.execute(select(Post).order_by(order))
    return result.scalars().all()
```

---

## Search

```python
@router.get("/posts/search")
async def search_posts(
    q: Annotated[str, Query(min_length=2, max_length=100)],
    db: DBSession = Depends(get_db),
):
    # Basic LIKE search
    result = await db.execute(
        select(Post)
        .where(
            Post.title.ilike(f"%{q}%") | Post.content.ilike(f"%{q}%")
        )
    )
    return result.scalars().all()


# PostgreSQL full-text search
@router.get("/posts/search")
async def search_posts_fts(
    q: str,
    db: DBSession = Depends(get_db),
):
    result = await db.execute(
        select(Post).where(
            func.to_tsvector("english", Post.title + " " + Post.content)
            .match(q, postgresql_regconfig="english")
        )
    )
    return result.scalars().all()
```

---

## Next Steps
→ `04_ERROR_STANDARDS.md` — Consistent error responses
