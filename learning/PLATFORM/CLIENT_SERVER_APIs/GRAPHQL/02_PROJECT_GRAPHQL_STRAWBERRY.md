# 02 — Project: GraphQL API with Strawberry + FastAPI

## Project Overview

Build a **Book Library API** with:
- Books, Authors, Reviews
- Full CRUD via Mutations
- DataLoader to solve N+1
- Subscriptions for real-time notifications
- Error handling

```
book-library-api/
├── main.py              # FastAPI app + Strawberry router
├── schema/
│   ├── types.py         # Strawberry type definitions
│   ├── queries.py       # Query resolvers
│   ├── mutations.py     # Mutation resolvers
│   └── subscriptions.py # Subscription resolvers
├── dataloaders.py       # DataLoader implementations
├── database.py          # In-memory fake DB
└── requirements.txt
```

---

## Setup

```bash
pip install strawberry-graphql[fastapi] fastapi uvicorn

# requirements.txt
strawberry-graphql[fastapi]==0.243.0
fastapi==0.115.0
uvicorn==0.30.0
```

---

## Database Layer (In-Memory)

```python
# database.py
from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional
import uuid

# ─── Data Models (plain dataclasses, not Strawberry types) ────────────────────

@dataclass
class AuthorDB:
    id: str
    name: str
    bio: str
    born_year: int

@dataclass
class BookDB:
    id: str
    title: str
    author_id: str
    isbn: str
    year: int
    genres: list[str]
    description: str

@dataclass
class ReviewDB:
    id: str
    book_id: str
    reviewer_name: str
    rating: int       # 1-5
    text: str
    created_at: datetime

# ─── Fake In-Memory Store ─────────────────────────────────────────────────────

authors: dict[str, AuthorDB] = {
    "author_1": AuthorDB("author_1", "George Orwell", "English novelist and essayist", 1903),
    "author_2": AuthorDB("author_2", "Frank Herbert", "American science fiction author", 1920),
    "author_3": AuthorDB("author_3", "Ursula K. Le Guin", "American author of SF and fantasy", 1929),
}

books: dict[str, BookDB] = {
    "book_1": BookDB("book_1", "1984", "author_1", "9780451524935", 1949, ["dystopia", "fiction"], "A dystopian novel about totalitarian society."),
    "book_2": BookDB("book_2", "Animal Farm", "author_1", "9780451526342", 1945, ["satire", "fiction"], "An allegorical novella."),
    "book_3": BookDB("book_3", "Dune", "author_2", "9780441013593", 1965, ["sci-fi", "epic"], "Epic science fiction set in desert world."),
    "book_4": BookDB("book_4", "The Left Hand of Darkness", "author_3", "9780441478125", 1969, ["sci-fi"], "A science fiction novel exploring gender."),
}

reviews: dict[str, ReviewDB] = {
    "review_1": ReviewDB("review_1", "book_1", "Alice", 5, "A masterpiece.", datetime(2024, 1, 15)),
    "review_2": ReviewDB("review_2", "book_1", "Bob", 4, "Haunting and relevant.", datetime(2024, 2, 10)),
    "review_3": ReviewDB("review_3", "book_3", "Carol", 5, "Best sci-fi ever written.", datetime(2024, 3, 1)),
}

# ─── DB Access Functions ──────────────────────────────────────────────────────

def get_author(author_id: str) -> Optional[AuthorDB]:
    return authors.get(author_id)

def get_authors_by_ids(ids: list[str]) -> list[Optional[AuthorDB]]:
    """Batch fetch — used by DataLoader."""
    return [authors.get(id) for id in ids]

def get_book(book_id: str) -> Optional[BookDB]:
    return books.get(book_id)

def get_all_books() -> list[BookDB]:
    return list(books.values())

def get_books_by_author(author_id: str) -> list[BookDB]:
    return [b for b in books.values() if b.author_id == author_id]

def get_reviews_by_book(book_id: str) -> list[ReviewDB]:
    return [r for r in reviews.values() if r.book_id == book_id]

def search_books(query: str) -> list[BookDB]:
    q = query.lower()
    return [
        b for b in books.values()
        if q in b.title.lower() or q in b.description.lower()
    ]
```

---

## Schema Types

```python
# schema/types.py
import strawberry
from strawberry import auto
from datetime import datetime
from typing import Optional, Annotated
from enum import Enum

# ─── Enums ────────────────────────────────────────────────────────────────────

@strawberry.enum
class SortOrder(Enum):
    ASC = "asc"
    DESC = "desc"

# ─── Object Types ─────────────────────────────────────────────────────────────

@strawberry.type
class Author:
    id: strawberry.ID
    name: str
    bio: str
    born_year: int
    books: list["Book"] = strawberry.field(description="All books by this author")

    @strawberry.field
    def books(self) -> list["Book"]:
        # This would cause N+1 — we fix it with DataLoader in the resolver
        from database import get_books_by_author
        from schema.types import book_from_db
        return [book_from_db(b) for b in get_books_by_author(self.id)]


@strawberry.type
class Book:
    id: strawberry.ID
    title: str
    isbn: str
    year: int
    genres: list[str]
    description: str
    author: "Author"    # Resolved via DataLoader
    reviews: list["Review"]
    average_rating: Optional[float]

    @strawberry.field
    def reviews(self) -> list["Review"]:
        from database import get_reviews_by_book
        return [review_from_db(r) for r in get_reviews_by_book(self.id)]

    @strawberry.field
    def average_rating(self) -> Optional[float]:
        from database import get_reviews_by_book
        book_reviews = get_reviews_by_book(self.id)
        if not book_reviews:
            return None
        return sum(r.rating for r in book_reviews) / len(book_reviews)


@strawberry.type
class Review:
    id: strawberry.ID
    reviewer_name: str
    rating: int
    text: str
    created_at: datetime


# ─── Input Types ──────────────────────────────────────────────────────────────

@strawberry.input
class CreateBookInput:
    title: str
    author_id: strawberry.ID
    isbn: str
    year: int
    genres: list[str]
    description: str = ""


@strawberry.input
class UpdateBookInput:
    title: Optional[str] = None
    year: Optional[int] = None
    genres: Optional[list[str]] = None
    description: Optional[str] = None


@strawberry.input
class CreateReviewInput:
    book_id: strawberry.ID
    reviewer_name: str
    rating: Annotated[int, strawberry.argument(description="Rating from 1 to 5")]
    text: str


# ─── Error Types ──────────────────────────────────────────────────────────────

@strawberry.type
class NotFoundError:
    message: str
    id: strawberry.ID


@strawberry.type
class ValidationError:
    message: str
    field: str


# Result unions (explicit error handling pattern)
BookResult = strawberry.union("BookResult", [Book, NotFoundError])
DeleteResult = strawberry.union("DeleteResult", [Book, NotFoundError])


# ─── Conversion Helpers ───────────────────────────────────────────────────────

def author_from_db(a) -> Author:
    return Author(id=a.id, name=a.name, bio=a.bio, born_year=a.born_year)

def book_from_db(b) -> Book:
    return Book(id=b.id, title=b.title, isbn=b.isbn, year=b.year,
                genres=b.genres, description=b.description,
                author=None, reviews=[], average_rating=None)

def review_from_db(r) -> Review:
    return Review(id=r.id, reviewer_name=r.reviewer_name,
                  rating=r.rating, text=r.text, created_at=r.created_at)
```

---

## DataLoader — Solving N+1

```python
# dataloaders.py
from strawberry.dataloader import DataLoader
from database import get_authors_by_ids
from schema.types import Author, author_from_db

async def batch_load_authors(author_ids: list[str]) -> list[Author]:
    """
    DataLoader batch function.

    Instead of N individual DB calls:
      SELECT * FROM authors WHERE id = 'author_1'
      SELECT * FROM authors WHERE id = 'author_1'   ← same author, duplicate!
      SELECT * FROM authors WHERE id = 'author_2'

    DataLoader collects all IDs in one tick, deduplicates, then:
      SELECT * FROM authors WHERE id IN ('author_1', 'author_2')

    One query. Always.
    """
    print(f"DataLoader: batch fetching authors {author_ids}")  # shows batching in action
    author_records = get_authors_by_ids(author_ids)
    return [author_from_db(a) if a else None for a in author_records]


def get_loaders():
    return {
        "author_loader": DataLoader(load_fn=batch_load_authors)
    }
```

---

## Queries

```python
# schema/queries.py
import strawberry
from strawberry.types import Info
from typing import Optional
from database import get_book, get_all_books, get_author, search_books
from schema.types import Book, Author, BookResult, NotFoundError, book_from_db, author_from_db


@strawberry.type
class Query:

    @strawberry.field(description="Get a book by its ID")
    async def book(self, id: strawberry.ID, info: Info) -> BookResult:
        """Returns Book or NotFoundError."""
        book_db = get_book(str(id))
        if not book_db:
            return NotFoundError(message=f"Book with id {id} not found", id=id)

        book = book_from_db(book_db)
        # Use DataLoader for author — batches with other author requests
        book.author = await info.context["author_loader"].load(book_db.author_id)
        return book

    @strawberry.field(description="Get all books with optional genre filter")
    async def books(
        self,
        info: Info,
        genre: Optional[str] = None,
        limit: int = 20,
        offset: int = 0,
    ) -> list[Book]:
        all_books = get_all_books()

        if genre:
            all_books = [b for b in all_books if genre.lower() in [g.lower() for g in b.genres]]

        paginated = all_books[offset:offset + limit]

        # Load all authors in a single batch via DataLoader
        results = []
        for book_db in paginated:
            book = book_from_db(book_db)
            # Schedule DataLoader fetch (batched at end of tick)
            book.author = await info.context["author_loader"].load(book_db.author_id)
            results.append(book)

        return results

    @strawberry.field(description="Get an author by ID")
    def author(self, id: strawberry.ID) -> Optional[Author]:
        author_db = get_author(str(id))
        return author_from_db(author_db) if author_db else None

    @strawberry.field(description="Search books by title or description")
    async def search_books(self, query: str, info: Info) -> list[Book]:
        matching = search_books(query)
        results = []
        for book_db in matching:
            book = book_from_db(book_db)
            book.author = await info.context["author_loader"].load(book_db.author_id)
            results.append(book)
        return results
```

---

## Mutations

```python
# schema/mutations.py
import strawberry
from strawberry.types import Info
from typing import Optional
import uuid
from datetime import datetime
from database import books, reviews, get_book, get_author, BookDB, ReviewDB
from schema.types import (
    Book, Review, BookResult, DeleteResult, NotFoundError, ValidationError,
    CreateBookInput, UpdateBookInput, CreateReviewInput,
    book_from_db, review_from_db
)


@strawberry.type
class Mutation:

    @strawberry.mutation(description="Create a new book")
    async def create_book(self, input: CreateBookInput, info: Info) -> BookResult:
        # Validate author exists
        if not get_author(str(input.author_id)):
            return NotFoundError(
                message=f"Author with id {input.author_id} not found",
                id=input.author_id,
            )

        # Validate rating range (if needed)
        if input.year < 1000 or input.year > 2100:
            return NotFoundError(message="Invalid year", id="")  # use ValidationError in union

        new_book = BookDB(
            id=f"book_{uuid.uuid4().hex[:8]}",
            title=input.title,
            author_id=str(input.author_id),
            isbn=input.isbn,
            year=input.year,
            genres=input.genres,
            description=input.description,
        )
        books[new_book.id] = new_book

        # Publish to subscription
        await info.context["pubsub"].publish("BOOK_ADDED", new_book)

        book = book_from_db(new_book)
        book.author = await info.context["author_loader"].load(new_book.author_id)
        return book

    @strawberry.mutation(description="Update an existing book's details")
    async def update_book(
        self,
        id: strawberry.ID,
        input: UpdateBookInput,
        info: Info,
    ) -> BookResult:
        book_db = get_book(str(id))
        if not book_db:
            return NotFoundError(message=f"Book {id} not found", id=id)

        # Apply updates (only update provided fields)
        if input.title is not None:
            book_db.title = input.title
        if input.year is not None:
            book_db.year = input.year
        if input.genres is not None:
            book_db.genres = input.genres
        if input.description is not None:
            book_db.description = input.description

        book = book_from_db(book_db)
        book.author = await info.context["author_loader"].load(book_db.author_id)
        return book

    @strawberry.mutation(description="Delete a book by ID")
    def delete_book(self, id: strawberry.ID) -> DeleteResult:
        book_db = books.pop(str(id), None)
        if not book_db:
            return NotFoundError(message=f"Book {id} not found", id=id)
        return book_from_db(book_db)

    @strawberry.mutation(description="Add a review for a book")
    def add_review(self, input: CreateReviewInput) -> Review:
        if not 1 <= input.rating <= 5:
            raise ValueError("Rating must be between 1 and 5")

        if not get_book(str(input.book_id)):
            raise ValueError(f"Book {input.book_id} not found")

        new_review = ReviewDB(
            id=f"review_{uuid.uuid4().hex[:8]}",
            book_id=str(input.book_id),
            reviewer_name=input.reviewer_name,
            rating=input.rating,
            text=input.text,
            created_at=datetime.utcnow(),
        )
        reviews[new_review.id] = new_review
        return review_from_db(new_review)
```

---

## Subscriptions

```python
# schema/subscriptions.py
import strawberry
from strawberry.types import Info
from typing import AsyncGenerator
from schema.types import Book, book_from_db


@strawberry.type
class Subscription:

    @strawberry.subscription(description="Receive real-time notifications when a new book is added")
    async def book_added(self, info: Info) -> AsyncGenerator[Book, None]:
        """
        Clients subscribe to this to get notified when any new book is created.
        Uses pub/sub pattern.
        """
        async with info.context["pubsub"].subscribe("BOOK_ADDED") as subscriber:
            async for book_db in subscriber:
                book = book_from_db(book_db)
                # Load author synchronously for subscription
                from database import get_author
                from schema.types import author_from_db
                author_db = get_author(book_db.author_id)
                book.author = author_from_db(author_db) if author_db else None
                yield book
```

---

## Simple Pub/Sub for Subscriptions

```python
# pubsub.py
import asyncio
from collections import defaultdict


class PubSub:
    """Simple in-memory pub/sub. In production use Redis pub/sub."""

    def __init__(self):
        self._subscribers: dict[str, list[asyncio.Queue]] = defaultdict(list)

    async def publish(self, topic: str, message):
        for queue in self._subscribers[topic]:
            await queue.put(message)

    class Subscription:
        def __init__(self, pubsub, topic):
            self.pubsub = pubsub
            self.topic = topic
            self.queue = asyncio.Queue()

        async def __aenter__(self):
            self.pubsub._subscribers[self.topic].append(self.queue)
            return self._generator()

        async def __aexit__(self, *args):
            self.pubsub._subscribers[self.topic].remove(self.queue)

        async def _generator(self):
            while True:
                yield await self.queue.get()

    def subscribe(self, topic: str):
        return self.Subscription(self, topic)


pubsub = PubSub()
```

---

## Main App Entry Point

```python
# main.py
import strawberry
from strawberry.fastapi import GraphQLRouter
from fastapi import FastAPI, Request
from schema.queries import Query
from schema.mutations import Mutation
from schema.subscriptions import Subscription
from dataloaders import get_loaders
from pubsub import pubsub


# ─── Build Schema ──────────────────────────────────────────────────────────────

schema = strawberry.Schema(
    query=Query,
    mutation=Mutation,
    subscription=Subscription,
)


# ─── Context Builder ───────────────────────────────────────────────────────────

async def get_context(request: Request) -> dict:
    """
    Context is created fresh for each request.
    DataLoaders MUST be created per-request (not shared) — they cache within a request.
    """
    return {
        **get_loaders(),   # Fresh DataLoader instances
        "pubsub": pubsub,  # Shared pub/sub instance
        "request": request,
    }


# ─── Create Router & App ───────────────────────────────────────────────────────

graphql_router = GraphQLRouter(
    schema,
    context_getter=get_context,
    graphiql=True,          # Enable GraphiQL playground at /graphql
)

app = FastAPI(title="Book Library GraphQL API")
app.include_router(graphql_router, prefix="/graphql")


@app.get("/")
def root():
    return {"message": "GraphQL API", "playground": "/graphql"}


# Run: uvicorn main:app --reload
# Open: http://localhost:8000/graphql  (GraphiQL playground)
```

---

## Example GraphQL Queries

### Get a Book

```graphql
query GetBook {
  book(id: "book_1") {
    ... on Book {
      id
      title
      year
      genres
      author {
        name
        bio
      }
      reviews {
        reviewerName
        rating
        text
      }
      averageRating
    }
    ... on NotFoundError {
      message
    }
  }
}
```

### Get All Books with Genre Filter

```graphql
query GetSciFiBooks {
  books(genre: "sci-fi", limit: 10, offset: 0) {
    id
    title
    year
    author {
      name
    }
    averageRating
  }
}
```

### Search Books

```graphql
query SearchBooks($query: String!) {
  searchBooks(query: $query) {
    id
    title
    description
    author {
      name
    }
  }
}

# Variables:
# { "query": "dystopian" }
```

### Create a Book (Mutation)

```graphql
mutation CreateBook($input: CreateBookInput!) {
  createBook(input: $input) {
    ... on Book {
      id
      title
      author {
        name
      }
    }
    ... on NotFoundError {
      message
      id
    }
  }
}

# Variables:
# {
#   "input": {
#     "title": "Brave New World",
#     "authorId": "author_1",
#     "isbn": "9780060850524",
#     "year": 1932,
#     "genres": ["dystopia", "fiction"],
#     "description": "A dystopian social science fiction novel."
#   }
# }
```

### Update a Book (Mutation)

```graphql
mutation UpdateBook($id: ID!, $input: UpdateBookInput!) {
  updateBook(id: $id, input: $input) {
    ... on Book {
      id
      title
      year
    }
    ... on NotFoundError {
      message
    }
  }
}

# Variables:
# { "id": "book_1", "input": { "year": 1950 } }
```

### Delete a Book (Mutation)

```graphql
mutation DeleteBook($id: ID!) {
  deleteBook(id: $id) {
    ... on Book {
      id
      title
    }
    ... on NotFoundError {
      message
    }
  }
}
```

### Add a Review (Mutation)

```graphql
mutation AddReview($input: CreateReviewInput!) {
  addReview(input: $input) {
    id
    reviewerName
    rating
    text
    createdAt
  }
}

# Variables:
# {
#   "input": {
#     "bookId": "book_3",
#     "reviewerName": "Dave",
#     "rating": 5,
#     "text": "Absolutely brilliant science fiction."
#   }
# }
```

### Real-Time Subscription

```graphql
subscription OnNewBook {
  bookAdded {
    id
    title
    year
    author {
      name
    }
  }
}

# Connect via WebSocket: ws://localhost:8000/graphql
# In GraphiQL: click the subscribe button — stays open
# Create a book via mutation in another tab to see the event arrive
```

---

## Using GraphiQL Playground

1. Start the server: `uvicorn main:app --reload`
2. Open `http://localhost:8000/graphql`
3. GraphiQL provides:
   - Auto-complete as you type (powered by introspection)
   - Schema explorer (click "Docs" panel)
   - Query history
   - Variables panel (bottom left) for parameterized queries
   - WebSocket support for subscriptions

```
┌──────────────────────────────────────────────────────┐
│  GraphiQL                                            │
│                                                      │
│  ┌─────────────────────┐  ┌────────────────────────┐ │
│  │  QUERY EDITOR        │  │  RESPONSE              │ │
│  │                      │  │                        │ │
│  │  query {             │  │  {                     │ │
│  │    books {           │  │    "data": {           │ │
│  │      title           │  │      "books": [...]    │ │
│  │    }                 │  │    }                   │ │
│  │  }                   │  │  }                     │ │
│  └─────────────────────┘  └────────────────────────┘ │
│                                                      │
│  ┌─────────────────────────────────────────────────┐ │
│  │  VARIABLES  { "limit": 5 }                      │ │
│  └─────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## Error Handling Patterns

### Pattern 1: Union Result Types (Recommended)

```graphql
# Schema uses union return type
type Mutation {
  createBook(input: CreateBookInput!): BookResult!
}

union BookResult = Book | NotFoundError | ValidationError
```

Benefits: Errors are part of the type system. Client must handle them explicitly. No uncaught exceptions.

### Pattern 2: GraphQL Errors (Top-Level)

When you raise an exception in a resolver, GraphQL catches it and adds to the `errors` array:

```python
@strawberry.mutation
def create_book(self, input: CreateBookInput) -> Book:
    if not get_author(str(input.author_id)):
        raise ValueError("Author not found")  # Becomes a GraphQL error
    ...
```

```json
{
  "data": { "createBook": null },
  "errors": [
    {
      "message": "Author not found",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["createBook"]
    }
  ]
}
```

> Prefer union result types for expected errors (not found, validation). Reserve GraphQL errors for unexpected failures.

---

## Key Takeaways

> DataLoaders are not optional — they are essential for production GraphQL. Without them, each nested object field causes a separate DB query.

> Create DataLoader instances per-request, not per-application. They cache within a request lifecycle.

> The union result type pattern (returning `Book | NotFoundError`) is safer than throwing exceptions — it forces clients to handle error cases at compile time.

> Subscriptions require WebSocket transport. Make sure your infrastructure (load balancer, reverse proxy) supports WebSocket upgrades.

---

## Next Steps
→ `../GRPC/01_GRPC_FUNDAMENTALS.md` — When to use gRPC instead of REST or GraphQL
