---
id: cell-order
name: Order Cell
boundedContextRef: bc-order
components:
  - comp-order-svc
  - comp-cart-svc
  - comp-promotion-svc
orgInternalApis:
  - Orders API
  - Cart API
  - Promotions API
---

# Order Cell

Handles cart, checkout, order lifecycle, and promotions. Coordinates with Payment and Catalog.

## Components

### order-service
- Type: `service`  ·  Language: `typescript`

Order lifecycle: placement → confirmation → shipment → delivery.

**Exposed APIs:**

- **`Orders API`** `REST` · `/api/v1/orders` · visibility: `org-internal` · auth: `jwt`
- **`Order Events`** `AsyncAPI` · visibility: `org-internal` · auth: `none` — OrderPlaced, OrderCancelled, OrderShipped

### cart-service
- Type: `service`  ·  Language: `typescript`

Manages shopping carts.

**Exposed APIs:**

- **`Cart API`** `REST` · `/api/v1/cart` · visibility: `org-internal` · auth: `jwt`

### promotion-service
- Type: `service`  ·  Language: `typescript`

Discount rules engine.

**Exposed APIs:**

- **`Promotions API`** `REST` · `/api/v1/promotions` · visibility: `org-internal` · auth: `jwt`
