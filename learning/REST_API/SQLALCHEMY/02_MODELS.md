# 02 — SQLAlchemy 2.0: Models & Mapped Classes

## Modern Model Definition (Mapped[])

```python
from sqlalchemy import String, Boolean, Text, Integer, Float, Numeric
from sqlalchemy import ForeignKey, UniqueConstraint, Index, CheckConstraint
from sqlalchemy import func, event
from sqlalchemy.orm import Mapped, mapped_column, relationship, validates
from sqlalchemy.dialects.postgresql import UUID, JSONB, ARRAY
from datetime import datetime
from decimal import Decimal
import uuid

from app.database import Base


class TimestampMixin:
    """Reusable timestamps — add to any model."""
    created_at: Mapped[datetime] = mapped_column(
        server_default=func.now(),
        nullable=False,
    )
    updated_at: Mapped[datetime] = mapped_column(
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )


class User(TimestampMixin, Base):
    __tablename__ = "users"

    # Primary key — integer autoincrement
    id: Mapped[int] = mapped_column(primary_key=True)

    # OR: UUID primary key
    # id: Mapped[uuid.UUID] = mapped_column(
    #     UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    # )

    # Strings
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)

    # Optional fields
    bio: Mapped[str | None] = mapped_column(Text, nullable=True)
    avatar_url: Mapped[str | None] = mapped_column(String(500))

    # Boolean
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    is_verified: Mapped[bool] = mapped_column(default=False)

    # Enum via string
    role: Mapped[str] = mapped_column(String(20), default="user")

    # Numbers
    credits: Mapped[int] = mapped_column(default=0)
    balance: Mapped[Decimal] = mapped_column(Numeric(10, 2), default=0)

    # PostgreSQL specific
    tags: Mapped[list[str] | None] = mapped_column(ARRAY(String))
    metadata_: Mapped[dict | None] = mapped_column("metadata", JSONB)

    # Relationships
    posts: Mapped[list["Post"]] = relationship(
        "Post",
        back_populates="author",
        cascade="all, delete-orphan",
        lazy="selectin",         # Always load with parent
    )
    profile: Mapped["UserProfile | None"] = relationship(
        "UserProfile",
        back_populates="user",
        uselist=False,           # One-to-one
        cascade="all, delete-orphan",
    )

    # Table constraints
    __table_args__ = (
        UniqueConstraint("email", name="uq_users_email"),
        CheckConstraint("role IN ('admin', 'moderator', 'user')", name="ck_users_role"),
        Index("ix_users_email_active", "email", "is_active"),
    )

    # Validator
    @validates("email")
    def validate_email(self, key, value):
        return value.lower().strip()

    def __repr__(self) -> str:
        return f"<User id={self.id} email={self.email}>"
```

---

## Relationships Deep Dive

```python
# One-to-Many
class Post(TimestampMixin, Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    content: Mapped[str] = mapped_column(Text)
    published: Mapped[bool] = mapped_column(default=False)

    author_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    category_id: Mapped[int | None] = mapped_column(ForeignKey("categories.id", ondelete="SET NULL"))

    author: Mapped["User"] = relationship("User", back_populates="posts")
    category: Mapped["Category | None"] = relationship("Category", back_populates="posts")
    tags: Mapped[list["Tag"]] = relationship("Tag", secondary="post_tags", back_populates="posts")
    comments: Mapped[list["Comment"]] = relationship("Comment", back_populates="post", cascade="all, delete-orphan")


# Many-to-Many via association table
from sqlalchemy import Table, Column

post_tags = Table(
    "post_tags",
    Base.metadata,
    Column("post_id", ForeignKey("posts.id", ondelete="CASCADE"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id", ondelete="CASCADE"), primary_key=True),
)


class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)
    posts: Mapped[list["Post"]] = relationship("Post", secondary="post_tags", back_populates="tags")


# Many-to-Many with extra data (association object)
class OrderItem(Base):
    __tablename__ = "order_items"
    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"), primary_key=True)
    product_id: Mapped[int] = mapped_column(ForeignKey("products.id"), primary_key=True)
    quantity: Mapped[int] = mapped_column(default=1)
    unit_price: Mapped[Decimal] = mapped_column(Numeric(10, 2))

    order: Mapped["Order"] = relationship("Order", back_populates="items")
    product: Mapped["Product"] = relationship("Product")
```

---

## Loading Strategies

```python
from sqlalchemy.orm import selectinload, joinedload, lazyload, noload

# lazy="select" (default) — N+1 problem! Load relation on access
# lazy="selectin" — Load with SELECT IN (recommended for collections)
# lazy="joined" — Load with JOIN (good for single objects)
# lazy="subquery" — Load with subquery
# lazy="noload" — Never load (raise error if accessed)

# Per-query override
result = await session.execute(
    select(User)
    .options(
        selectinload(User.posts)               # Load posts with SELECT IN
        .selectinload(Post.comments),          # Then load comments
        joinedload(User.profile),              # Load profile with JOIN
    )
)
```

---

## Hybrid Properties

```python
from sqlalchemy.orm import hybrid_property
from sqlalchemy import case

class User(Base):
    ...
    first_name: Mapped[str] = mapped_column(String(50))
    last_name: Mapped[str] = mapped_column(String(50))

    @hybrid_property
    def full_name(self) -> str:
        return f"{self.first_name} {self.last_name}"

    @full_name.expression
    def full_name(cls):
        # SQL expression for querying
        return cls.first_name + " " + cls.last_name

# Usage:
# user.full_name            → Python: "Alice Smith"
# select(User).where(User.full_name == "Alice Smith")  → SQL
```

---

## Model Events

```python
@event.listens_for(User, "before_insert")
def set_defaults(mapper, connection, target):
    if not target.role:
        target.role = "user"


@event.listens_for(User.password, "set")
def hash_password_on_set(target, value, oldvalue, initiator):
    if value and not value.startswith("$2b$"):
        target.hashed_password = pwd_context.hash(value)
```

---

## Next Steps
→ `03_QUERIES.md` — Advanced query patterns
