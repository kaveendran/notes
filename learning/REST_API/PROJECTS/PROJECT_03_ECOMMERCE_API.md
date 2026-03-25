# Project 03 — E-Commerce API (Full Production)

## Goal
Build a production-grade e-commerce backend. Master transactions, payment integration, inventory management, async jobs, and advanced patterns.

## What You'll Practice
- Complex transactions (atomic operations)
- Inventory management with race condition prevention
- Payment flow (Stripe integration)
- Order state machine
- Background processing (Celery)
- Multi-image upload
- Advanced caching
- Rate limiting
- Production deployment

---

## Data Models

```
User
├── addresses (One-to-Many)
├── orders (One-to-Many)
└── cart (One-to-One)

Product
├── category (Category)
├── images (One-to-Many)
├── variants (One-to-Many — size, color)
└── reviews (One-to-Many)

Cart
├── user (One-to-One)
└── items (One-to-Many → CartItem)

CartItem
├── cart (Cart)
└── product_variant (ProductVariant)

Order
├── user (User)
├── shipping_address (Address)
├── items (One-to-Many → OrderItem)
├── payment (One-to-One → Payment)
└── status: pending|confirmed|processing|shipped|delivered|cancelled

OrderItem
├── order (Order)
├── product_variant (ProductVariant)
├── quantity: int
└── unit_price: Decimal (snapshot at purchase time!)

Payment
├── order (Order)
├── stripe_payment_intent_id: str
├── amount: Decimal
└── status: pending|succeeded|failed|refunded
```

---

## Critical Migration: Order Status

```python
# Migration: add order_status enum type (PostgreSQL)
def upgrade():
    op.execute("""
        CREATE TYPE order_status AS ENUM (
            'pending', 'confirmed', 'processing',
            'shipped', 'delivered', 'cancelled', 'refunded'
        )
    """)
    op.add_column('orders',
        sa.Column('status', sa.Enum('pending', 'confirmed', 'processing',
                                    'shipped', 'delivered', 'cancelled', 'refunded',
                                    name='order_status'), nullable=False, server_default='pending')
    )

def downgrade():
    op.drop_column('orders', 'status')
    op.execute("DROP TYPE order_status")
```

---

## Key Patterns

### Inventory Lock (Prevent Overselling)

```python
from sqlalchemy import select, update
from sqlalchemy.dialects.postgresql import LOCK

async def reserve_inventory(db: AsyncSession, variant_id: int, quantity: int) -> bool:
    """Lock and reserve inventory atomically."""
    async with db.begin():
        # Lock the row
        result = await db.execute(
            select(ProductVariant)
            .where(ProductVariant.id == variant_id)
            .with_for_update()   # Row-level lock
        )
        variant = result.scalar_one_or_none()

        if not variant or variant.stock < quantity:
            return False

        await db.execute(
            update(ProductVariant)
            .where(ProductVariant.id == variant_id)
            .values(stock=ProductVariant.stock - quantity)
        )
        return True
```

### Order Creation (Full Transaction)

```python
async def create_order(
    db: AsyncSession,
    user_id: int,
    cart_id: int,
    address_id: int,
) -> Order:
    async with db.begin():
        # 1. Get cart with items
        cart = await cart_repo.get_with_items(db, cart_id)

        # 2. Reserve inventory for each item
        for item in cart.items:
            success = await reserve_inventory(db, item.variant_id, item.quantity)
            if not success:
                raise OutOfStockError(f"{item.variant.product.name} is out of stock")

        # 3. Create order with snapshot prices
        order = Order(
            user_id=user_id,
            shipping_address_id=address_id,
            status="pending",
        )
        db.add(order)
        await db.flush()

        for item in cart.items:
            order_item = OrderItem(
                order_id=order.id,
                variant_id=item.variant_id,
                quantity=item.quantity,
                unit_price=item.variant.price,   # SNAPSHOT price!
            )
            db.add(order_item)

        # 4. Create Stripe payment intent
        payment_intent = await stripe.PaymentIntent.create_async(
            amount=int(order.total * 100),   # Stripe uses cents
            currency="usd",
            metadata={"order_id": str(order.id)},
        )

        payment = Payment(
            order_id=order.id,
            stripe_payment_intent_id=payment_intent.id,
            amount=order.total,
            status="pending",
        )
        db.add(payment)

        # 5. Clear cart
        await cart_repo.clear(db, cart_id)

        return order
```

### Order State Machine

```python
VALID_TRANSITIONS = {
    "pending": ["confirmed", "cancelled"],
    "confirmed": ["processing", "cancelled"],
    "processing": ["shipped"],
    "shipped": ["delivered"],
    "delivered": ["refunded"],
    "cancelled": [],
    "refunded": [],
}

async def transition_order(order: Order, new_status: str) -> Order:
    if new_status not in VALID_TRANSITIONS.get(order.status, []):
        raise InvalidStateTransition(
            f"Cannot transition from {order.status} to {new_status}"
        )
    order.status = new_status
    await db.flush()
    return order
```

---

## API Endpoints

```
Products:
  GET    /products                 ?category=&min_price=&max_price=&in_stock=true
  POST   /products                 (admin)
  GET    /products/{slug}
  PATCH  /products/{slug}          (admin)
  POST   /products/{slug}/images   (admin)
  GET    /products/{slug}/reviews

Cart:
  GET    /cart
  POST   /cart/items
  PATCH  /cart/items/{item_id}
  DELETE /cart/items/{item_id}
  DELETE /cart                     (clear cart)

Orders:
  POST   /orders                   (checkout)
  GET    /orders
  GET    /orders/{order_id}
  POST   /orders/{order_id}/cancel

Payments:
  POST   /payments/webhook          (Stripe webhook)

Admin:
  GET    /admin/orders              ?status=pending
  PATCH  /admin/orders/{id}/status
  GET    /admin/inventory
  PATCH  /admin/products/{id}/stock
```

---

## Stretch Goals
- [ ] Coupon/discount codes
- [ ] Wishlist
- [ ] Product recommendations
- [ ] Order tracking with real-time updates (WebSocket)
- [ ] Multi-currency support
- [ ] Seller portal (multi-vendor)
- [ ] Analytics dashboard
