# 06 — GraphQL Federation

## The Problem Federation Solves

As a company grows, a monolithic GraphQL schema becomes a bottleneck:

```
Monolith problem:
  - Single GraphQL server owns ALL types: User, Order, Product, Payment, Inventory
  - Every team deploys to the same service
  - Schema conflicts between teams
  - One team's bug takes down the entire graph

Reality:
  - User service team owns User, Profile
  - Orders service team owns Order, LineItem
  - Catalog service team owns Product, Category
  - Payments service team owns Invoice, Transaction
```

Federation lets each team own their piece of the schema while clients see one unified graph.

---

## Federation Architecture

```
                        CLIENTS
                           │
                           ▼
              ┌────────────────────────┐
              │     APOLLO ROUTER      │  ← Gateway — the single entry point
              │   (or Apollo Gateway)  │    Composes subgraph schemas
              │                        │    Routes queries to correct subgraph
              └─────────┬──────────────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
         ▼              ▼              ▼
  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
  │  USERS      │ │  PRODUCTS   │ │  ORDERS     │
  │  SUBGRAPH   │ │  SUBGRAPH   │ │  SUBGRAPH   │
  │             │ │             │ │             │
  │  User       │ │  Product    │ │  Order      │
  │  Profile    │ │  Category   │ │  LineItem   │
  │             │ │  Review     │ │             │
  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
         │               │               │
         ▼               ▼               ▼
     Users DB        Products DB      Orders DB
```

---

## Core Federation Concepts

### 1. Entities

An entity is a type that can be referenced and extended across subgraphs. It must have a primary key via `@key`.

```graphql
# Users subgraph — owns the User type
type User @key(fields: "id") {
  id: ID!
  email: String!
  name: String!
  createdAt: DateTime!
}
```

```graphql
# Orders subgraph — references User but doesn't re-define it
# Stub: tells federation "this type lives elsewhere, I only need its key"
type User @key(fields: "id") {
  id: ID!                                    # Must match Users subgraph key
  orders: [Order!]! @external              # Not defined here — just referenced
}

# Orders subgraph extends User with order-related fields
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!    # Orders subgraph resolves this field
}

type Order @key(fields: "id") {
  id: ID!
  customer: User!        # Reference to User entity
  lineItems: [LineItem!]!
  total: Float!
  status: OrderStatus!
}
```

### 2. Reference Resolver

Each subgraph must implement `__resolveReference` for its entities — this is how the gateway fetches an entity by its key:

```python
# orders_subgraph/schema.py
import strawberry
from strawberry.federation.schema_directives import Key

@strawberry.federation.type(keys=["id"])
class User:
    id: strawberry.ID

    @classmethod
    async def resolve_reference(cls, id: strawberry.ID) -> "User":
        """
        Gateway calls this when it needs to fetch a User entity for this subgraph.
        E.g., to resolve User.orders, it calls resolve_reference with the user's id.
        """
        return cls(id=id)

    @strawberry.field
    async def orders(self) -> list["Order"]:
        return await get_orders_by_user_id(self.id)
```

### 3. The Supergraph

The gateway composes all subgraph schemas into one unified supergraph. Clients query this as if it were a single schema.

```graphql
# What clients see — unified supergraph
type User {
  id: ID!
  email: String!          # From Users subgraph
  name: String!           # From Users subgraph
  orders: [Order!]!       # From Orders subgraph — gateway stitches this
  reviews: [Review!]!     # From Products subgraph
}

type Order {
  id: ID!
  customer: User!         # Gateway fetches from Users subgraph
  lineItems: [LineItem!]!
  total: Float!
}
```

---

## Strawberry Federation Example

### Users Subgraph

```python
# users_subgraph/schema.py
import strawberry
from strawberry.federation.schema_directives import Key
from datetime import datetime

@strawberry.federation.type(keys=["id"])
class User:
    id: strawberry.ID
    email: str
    name: str
    created_at: datetime

    @classmethod
    async def resolve_reference(cls, id: strawberry.ID) -> "User":
        """Called by gateway to fetch user by ID."""
        db_user = await get_user_by_id(str(id))
        if not db_user:
            return None
        return User(
            id=db_user.id,
            email=db_user.email,
            name=db_user.name,
            created_at=db_user.created_at,
        )


@strawberry.type
class Query:
    @strawberry.field
    async def user(self, id: strawberry.ID) -> User | None:
        return await User.resolve_reference(id)

    @strawberry.field
    async def me(self, info) -> User | None:
        return info.context.get("user")


schema = strawberry.federation.Schema(query=Query, enable_federation_2=True)

# main.py — FastAPI + Strawberry federation
from strawberry.fastapi import GraphQLRouter
app = FastAPI()
app.include_router(GraphQLRouter(schema), prefix="/graphql")
# Runs on: http://localhost:4001/graphql
```

### Orders Subgraph

```python
# orders_subgraph/schema.py
import strawberry
from enum import Enum

@strawberry.enum
class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"


@strawberry.type
class LineItem:
    product_id: strawberry.ID
    quantity: int
    unit_price: float


@strawberry.federation.type(keys=["id"])
class Order:
    id: strawberry.ID
    customer_id: str
    line_items: list[LineItem]
    total: float
    status: OrderStatus

    @classmethod
    async def resolve_reference(cls, id: strawberry.ID) -> "Order":
        return await get_order_by_id(str(id))

    @strawberry.field
    def customer(self) -> "UserRef":
        """Reference to User entity — gateway resolves this."""
        return UserRef(id=self.customer_id)


# Stub: reference to User entity from another subgraph
@strawberry.federation.type(keys=["id"], extend=True)
class UserRef:
    id: strawberry.ID = strawberry.federation.field(external=True)

    @strawberry.field
    async def orders(self) -> list[Order]:
        """Orders subgraph owns this field on User."""
        return await get_orders_by_user_id(str(self.id))


@strawberry.type
class Query:
    @strawberry.field
    async def order(self, id: strawberry.ID) -> Order | None:
        return await Order.resolve_reference(id)

    @strawberry.field
    async def my_orders(self, info) -> list[Order]:
        user = info.context.get("user")
        if not user:
            return []
        return await get_orders_by_user_id(user.id)


schema = strawberry.federation.Schema(query=Query, enable_federation_2=True)
# Runs on: http://localhost:4002/graphql
```

### Products Subgraph

```python
# products_subgraph/schema.py
import strawberry

@strawberry.federation.type(keys=["id"])
class Product:
    id: strawberry.ID
    name: str
    price: float
    description: str
    sku: str

    @classmethod
    async def resolve_reference(cls, id: strawberry.ID) -> "Product":
        return await get_product_by_id(str(id))


@strawberry.federation.type(keys=["id"], extend=True)
class UserRef:
    id: strawberry.ID = strawberry.federation.field(external=True)

    @strawberry.field
    async def reviews(self) -> list["Review"]:
        return await get_reviews_by_user_id(str(self.id))


@strawberry.type
class Review:
    id: strawberry.ID
    rating: int
    text: str
    product: Product
    reviewer: UserRef


@strawberry.type
class Query:
    @strawberry.field
    async def product(self, id: strawberry.ID) -> Product | None:
        return await Product.resolve_reference(id)

    @strawberry.field
    async def products(self, limit: int = 20) -> list[Product]:
        return await get_all_products(limit=limit)


schema = strawberry.federation.Schema(query=Query, enable_federation_2=True)
# Runs on: http://localhost:4003/graphql
```

---

## Apollo Router (Gateway)

```yaml
# router.yaml — Apollo Router configuration
federation_version: 2

subgraphs:
  users:
    routing_url: http://localhost:4001/graphql
  orders:
    routing_url: http://localhost:4002/graphql
  products:
    routing_url: http://localhost:4003/graphql

# Run with:
# ./router --config router.yaml --supergraph supergraph.graphql
```

```bash
# Compose the supergraph from subgraph schemas
# Install Rover CLI: https://www.apollographql.com/docs/rover/
rover supergraph compose --config ./supergraph.yaml > supergraph.graphql

# supergraph.yaml
federation_version: =2.6.0
subgraphs:
  users:
    routing_url: http://localhost:4001/graphql
    schema:
      subgraph_url: http://localhost:4001/graphql
  orders:
    routing_url: http://localhost:4002/graphql
    schema:
      subgraph_url: http://localhost:4002/graphql
  products:
    routing_url: http://localhost:4003/graphql
    schema:
      subgraph_url: http://localhost:4003/graphql
```

---

## How the Gateway Resolves Cross-Subgraph Queries

```graphql
# Client query hitting the gateway
query GetMyOrders {
  me {
    name              # ← Users subgraph
    email             # ← Users subgraph
    orders {          # ← Orders subgraph
      id
      total
      status
      lineItems {     # ← Orders subgraph
        productId
        quantity
      }
    }
    reviews {         # ← Products subgraph
      rating
      text
    }
  }
}
```

Gateway execution plan:

```
1. Send to Users subgraph:
   query { me { name email id } }
   → Returns: { me: { id: "u1", name: "Alice", email: "..." } }

2. Parallel — send to Orders subgraph with entity key:
   query { _entities(representations: [{__typename: "User", id: "u1"}]) {
     ... on User { orders { id total status lineItems { productId quantity } } }
   }}
   → Returns: orders for u1

3. Parallel — send to Products subgraph with entity key:
   query { _entities(representations: [{__typename: "User", id: "u1"}]) {
     ... on User { reviews { rating text } }
   }}
   → Returns: reviews for u1

4. Gateway merges results → single response to client
```

The gateway optimizes: subgraph queries for steps 2 and 3 run in parallel.

---

## Schema Ownership Rules

### @key — Primary key for entity lookup
```graphql
type Product @key(fields: "id") { ... }
type User @key(fields: "id email") { ... }  # composite key
```

### @external — Field defined in another subgraph
```graphql
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!    # Our addition
}
```

### @requires — Field requires another external field to resolve
```graphql
extend type Product @key(fields: "id") {
  id: ID! @external
  weight: Float @external
  shippingEstimate: Float @requires(fields: "weight")
  # Gateway fetches weight from owning subgraph first, then calls this resolver
}
```

### @provides — Optimization: declare which fields will be provided
```graphql
type Order @key(fields: "id") {
  id: ID!
  customer: User! @provides(fields: "name")
  # Gateway can skip the Users subgraph for customer.name — Order knows it
}
```

---

## Federation vs Schema Stitching

| Aspect | Federation | Schema Stitching |
|--------|-----------|-----------------|
| Architecture | Subgraphs own types | Gateway merges schemas |
| Type ownership | One subgraph per type | Types can be merged/extended anywhere |
| Learning curve | Medium | Higher |
| Performance | Gateway plans optimal queries | Can be less efficient |
| Error isolation | Subgraph failures are isolated | Depends on implementation |
| Tooling | Apollo Router, Rover CLI | graphql-mesh, graphql-tools |
| Industry adoption | Dominant standard | Used in legacy systems |
| When to use | New microservice graphs | Consolidating existing GraphQL APIs |

> Federation is the industry standard for new projects. Use schema stitching only when integrating existing GraphQL APIs you don't control.

---

## When to Use Federation

**Use Federation when:**
- Multiple teams own different parts of the domain
- Services are deployed and scaled independently
- You want a unified client-facing API
- Teams use different languages (each subgraph can be any language)

**Don't use Federation when:**
- Small team with a single service
- Starting out — monolith GraphQL first, federate later when you feel the pain
- All data lives in one database — federation won't help, just adds complexity

> Start with a monolith. When you have 3+ teams fighting over the schema and deployment velocity suffers, that's when you federate.

---

## Resources

| Resource | What it covers |
|----------|---------------|
| [Apollo Federation Docs](https://www.apollographql.com/docs/federation/) | Official complete reference |
| [Strawberry Federation Docs](https://strawberry.rocks/docs/guides/federation) | Python-specific implementation |
| [Apollo Router](https://www.apollographql.com/docs/router/) | Production gateway (Rust-based) |
| [Rover CLI](https://www.apollographql.com/docs/rover/) | Schema composition and publishing |
| [Federation Design Principles](https://www.apollographql.com/docs/federation/building-supergraphs/about-graphs/) | Entity design, schema governance |

---

## Section Summary: GraphQL Curriculum

You've completed the GraphQL section. Here's what you can now build:

```
01_GRAPHQL_FUNDAMENTALS     → Schema design, type system, resolvers, N+1 problem
02_PROJECT_GRAPHQL_STRAWBERRY → Full CRUD API: queries, mutations, subscriptions, DataLoader
03_ADVANCED_PATTERNS        → Cursor pagination, fragments, directives, custom scalars
04_AUTH_AND_SECURITY        → JWT auth, authorization patterns, attack prevention
05_PERFORMANCE_AND_CACHING  → DataLoader internals, APQ, Redis caching, monitoring
06_FEDERATION               → Multi-team supergraphs, subgraph composition, Apollo Router
```

→ Next in curriculum: `../GRPC/01_GRPC_FUNDAMENTALS.md`
