# Domain Model Prompt — v1

**Persona:** Domain Expert (Marcus Reid)
**Date:** 2025-01-13
**Stage:** DDD analysis
**Derived from:** requirements v2 (approved 2025-01-12)

---

Please derive the domain model from the approved requirements. A few architectural hints:

- Treat **Catalog** and **Orders** as our core subdomains — that's where we differentiate.
- **Payments** should be a supporting subdomain — we're wrapping Stripe/PayPal, not owning payment logic.
- **Promotions** should be its own bounded context inside the Orders space — coupon redemption is tightly coupled to cart pricing.
- **Notifications** is a generic subdomain — use a clean event-based integration; the notification service should never know about orders directly.
- **Identity / Auth** is generic — treat it as an upstream open-host service that other contexts consume.

Use event storming output as the basis. Make sure domain events are in past tense.
