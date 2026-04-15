# Architecture Prompt — v1

**Persona:** Software Architect (Priya Nair)
**Date:** 2025-01-14
**Stage:** Cell-based architecture
**Derived from:** domain-model v1 (approved 2025-01-13)

---

Map the domain model onto OpenChoreo cells. Key architectural guidance:

**Cell boundaries:** Each bounded context becomes one cell. Identity is shared across cells — expose it as an org-internal open-host cell.

**API visibility:**
- Catalog's Products API and Search API → public (storefront consumers + potential partner integrations)
- Catalog's Inventory API → org-internal only (only Order cell touches it)
- Order's Orders API, Cart API → public (storefront)
- Payment's Payments API → org-internal with mTLS (only Order cell calls it)
- Identity's Auth API → public (login/register from storefront)
- Notification has no inbound APIs — purely event-driven

**Async communication:** Use AsyncAPI events (via OC's event broker) for:
- Order → Payment: OrderPlaced event triggers payment initiation
- Order → Notification: order lifecycle events (confirmed/shipped/delivered/refund)
- Catalog → Notification: LowStockReached event
- Catalog → Order: ProductPublished/Archived for catalog sync

**Languages:**
- catalog-service: Go (high read throughput)
- search-service: Go
- order-service, cart-service, promotion-service: TypeScript
- payment-service: Go (low latency critical path)
- stripe-adapter, paypal-adapter: TypeScript (easier SDK)
- notification-service: TypeScript
- identity-service: TypeScript
- storefront-web: TypeScript (React)
- storefront-bff: TypeScript (Node/Hono)
