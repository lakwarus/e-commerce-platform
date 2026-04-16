# Domain Model

Bounded contexts, aggregates, and the relationships between them for the E-Commerce Platform.

## Subdomains

- **Core:** Catalog, Order
- **Supporting:** Payment, Identity
- **Generic:** Notification

## Bounded Contexts

- [**Catalog**](./bounded-contexts/catalog.md) — Owns products, categories, SKUs, and inventory levels.
- [**Order**](./bounded-contexts/order.md) — Handles cart, checkout, order lifecycle, and promotions.
- [**Payment**](./bounded-contexts/payment.md) — Wraps third-party payment gateways behind an ACL.
- [**Identity**](./bounded-contexts/identity.md) — Manages customer accounts, authentication, and staff roles.
- [**Notification**](./bounded-contexts/notification.md) — Purely event-driven; dispatches email/SMS.

## See also

- [Context Map](./context-map.md)
- [Domain Events](./events.md)
- [`agent-context.json`](./agent-context.json) — machine-readable summary for AI agents
