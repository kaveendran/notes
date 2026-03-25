# 04 — SQLAlchemy 2.0: Relationships

## Relationship Types Summary

| Type | Example | SQLAlchemy |
|------|---------|-----------|
| One-to-Many | User → Posts | `relationship("Post", back_populates="author")` |
| Many-to-One | Post → User | `relationship("User", back_populates="posts")` |
| One-to-One | User → Profile | `relationship(..., uselist=False)` |
| Many-to-Many | Post ↔ Tag | `relationship(..., secondary="post_tags")` |
| Self-referential | Category → SubCategories | `relationship("Category", remote_side=[id])` |

---

## One-to-Many (Most Common)

```python
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    posts: Mapped[list["Post"]] = relationship("Post", back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship("User", back_populates="posts")


# Usage
user = await session.get(User, 1)
new_post = Post(title="Hello", content="World", author=user)
# OR: new_post = Post(title="Hello", author_id=user.id)
session.add(new_post)
await session.commit()

# Access relationship (loaded via selectin)
user = await session.execute(
    select(User).options(selectinload(User.posts)).where(User.id == 1)
)
user = result.scalar_one()
for post in user.posts:
    print(post.title)
```

---

## One-to-One

```python
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    profile: Mapped["UserProfile | None"] = relationship(
        "UserProfile",
        back_populates="user",
        uselist=False,
        cascade="all, delete-orphan",
    )


class UserProfile(Base):
    __tablename__ = "user_profiles"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), unique=True)
    bio: Mapped[str | None] = mapped_column(Text)
    website: Mapped[str | None] = mapped_column(String(500))
    user: Mapped["User"] = relationship("User", back_populates="profile")
```

---

## Many-to-Many

```python
# Association table (no extra data)
post_tags = Table(
    "post_tags", Base.metadata,
    Column("post_id", ForeignKey("posts.id", ondelete="CASCADE"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id", ondelete="CASCADE"), primary_key=True),
)

class Post(Base):
    __tablename__ = "posts"
    tags: Mapped[list["Tag"]] = relationship("Tag", secondary=post_tags, back_populates="posts")

class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)
    posts: Mapped[list["Post"]] = relationship("Post", secondary=post_tags, back_populates="tags")


# Many-to-Many with extra columns (association object)
class PostTag(Base):
    __tablename__ = "post_tags"
    post_id: Mapped[int] = mapped_column(ForeignKey("posts.id"), primary_key=True)
    tag_id: Mapped[int] = mapped_column(ForeignKey("tags.id"), primary_key=True)
    added_by: Mapped[int] = mapped_column(ForeignKey("users.id"))
    added_at: Mapped[datetime] = mapped_column(server_default=func.now())

    post: Mapped["Post"] = relationship("Post", back_populates="post_tags")
    tag: Mapped["Tag"] = relationship("Tag")


class Post(Base):
    post_tags: Mapped[list["PostTag"]] = relationship("PostTag", back_populates="post")

    @property
    def tags(self) -> list["Tag"]:
        return [pt.tag for pt in self.post_tags]
```

---

## Self-Referential (Tree/Hierarchy)

```python
# Categories with subcategories
class Category(Base):
    __tablename__ = "categories"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    parent_id: Mapped[int | None] = mapped_column(ForeignKey("categories.id"))

    parent: Mapped["Category | None"] = relationship(
        "Category",
        back_populates="children",
        remote_side="Category.id",   # Points to self
    )
    children: Mapped[list["Category"]] = relationship(
        "Category",
        back_populates="parent",
    )


# Self-referential many-to-many (followers/following)
followers = Table(
    "followers", Base.metadata,
    Column("follower_id", ForeignKey("users.id"), primary_key=True),
    Column("followed_id", ForeignKey("users.id"), primary_key=True),
)

class User(Base):
    following: Mapped[list["User"]] = relationship(
        "User",
        secondary=followers,
        primaryjoin=id == followers.c.follower_id,
        secondaryjoin=id == followers.c.followed_id,
        back_populates="followers",
    )
    followers: Mapped[list["User"]] = relationship(
        "User",
        secondary=followers,
        primaryjoin=id == followers.c.followed_id,
        secondaryjoin=id == followers.c.follower_id,
        back_populates="following",
    )
```

---

## Cascade Options

```python
# all, delete, delete-orphan, save-update, merge, expunge, refresh-expire

# Most common:
posts: Mapped[list["Post"]] = relationship(
    "Post",
    cascade="all, delete-orphan",   # Delete posts when user deleted
)

# Just save (no delete cascade)
posts: Mapped[list["Post"]] = relationship(
    "Post",
    cascade="save-update, merge",
)

# FK-level cascade (at DB level — faster)
author_id: Mapped[int] = mapped_column(
    ForeignKey("users.id", ondelete="CASCADE")   # DB enforces cascade
)
```

---

## Eager vs Lazy Loading — The N+1 Problem

```python
# ❌ N+1 Problem
users = (await session.execute(select(User))).scalars().all()
for user in users:
    print(user.posts)   # Each access fires a new SELECT! 100 users = 101 queries

# ✅ selectinload — 2 queries total
result = await session.execute(
    select(User).options(selectinload(User.posts))
)
users = result.scalars().all()
for user in users:
    print(user.posts)   # Already loaded — no extra queries

# ✅ joinedload — 1 query (JOIN)
result = await session.execute(
    select(User).options(joinedload(User.profile))   # Good for single objects
)

# ✅ Nested loading
result = await session.execute(
    select(User).options(
        selectinload(User.posts)
            .selectinload(Post.comments)
            .joinedload(Comment.author),
        joinedload(User.profile),
    )
)
```

---

## Next Steps
→ `05_ASYNC.md` — Async-specific patterns and gotchas
