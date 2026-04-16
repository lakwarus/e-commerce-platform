# Domain Events

All past-tense events emitted across bounded contexts.

## Catalog

### `ProductPublished`
- Emitted by: Product
- A product became visible in the catalog.

### `PriceChanged`
- Emitted by: Product
- The price of a SKU changed.

### `StockReserved`
- Emitted by: Inventory
- Stock was reserved for an order.

### `StockDepleted`
- Emitted by: Inventory
- A SKU is now out of stock.

## Order

### `CartAbandoned`
- Emitted by: Cart
- Cart has been idle past threshold.

### `OrderPlaced`
- Emitted by: Order
- Customer completed checkout.

### `OrderCancelled`
- Emitted by: Order
- Order was cancelled before shipment.

### `OrderShipped`
- Emitted by: Order
- Order left the warehouse.

### `PromoApplied`
- Emitted by: Promotion
- A promo was applied to a cart.

## Payment

### `PaymentCaptured`
- Emitted by: Payment
- Funds captured successfully.

### `PaymentFailed`
- Emitted by: Payment
- Capture or authorization failed.

### `RefundIssued`
- Emitted by: Payment
- A refund was issued to the customer.

## Identity

### `CustomerRegistered`
- Emitted by: Customer
- A new customer account was created.

## Notification

### `NotificationSent`
- Emitted by: Notification
- Message was successfully dispatched.
