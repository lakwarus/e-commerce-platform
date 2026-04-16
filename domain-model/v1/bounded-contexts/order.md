---
id: bc-order
name: Order
subdomain: core
aggregates:
  - Cart
  - Order
  - Promotion
exposedEvents:
  - evt-order-placed
  - evt-order-cancelled
  - evt-order-shipped
consumedEvents:
  - evt-payment-captured
  - evt-payment-failed
  - evt-stock-depleted
---

# Order

Handles cart, checkout, order lifecycle, and promotions. Coordinates with Payment and Catalog.

## Ubiquitous Language

- **Order** — A customer's committed purchase intent, transitioning through a lifecycle.
- **Cart** — A customer's transient, unpaid collection of items.
- **Promotion** — A discount rule applied to a cart or order.

## Aggregates

### Cart

Transient collection of line items before checkout.

- Root entity: `Cart`
- Entities: `CartLineItem`
- Value objects: `Money`, `Quantity`
- Commands: `AddItem`, `RemoveItem`, `ApplyPromo`

**Events:** `CartAbandoned`

### Order

Aggregate root for a placed order and its lifecycle.

- Root entity: `Order`
- Entities: `OrderLine`, `Shipment`
- Value objects: `Money`, `Address`, `OrderStatus`
- Commands: `PlaceOrder`, `ConfirmOrder`, `Cancel`, `Ship`, `Deliver`

**Events:** `OrderPlaced`, `OrderCancelled`, `OrderShipped`

### Promotion

A discount rule engine — review flagged for possible split to own BC.

- Root entity: `Promotion`
- Value objects: `DiscountRule`, `DateRange`
- Commands: `CreatePromo`, `Deactivate`

**Events:** `PromoApplied`
