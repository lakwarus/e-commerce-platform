---
id: bc-payment
name: Payment
subdomain: supporting
aggregates:
  - Payment
exposedEvents:
  - evt-payment-captured
  - evt-payment-failed
  - evt-refund-issued
consumedEvents:
  - evt-order-placed
---

# Payment

Wraps third-party payment gateways (Stripe, PayPal) behind an anti-corruption layer.

## Ubiquitous Language

- **Payment** — A customer's attempt to settle an order — owns authorization, capture, refund.
- **Gateway** — An external provider — wrapped by an adapter inside this BC.

## Aggregates

### Payment

Lifecycle of a single payment intent.

- Root entity: `Payment`
- Entities: `Refund`
- Value objects: `Money`, `GatewayRef`
- Commands: `Authorize`, `Capture`, `Refund`

**Events:** `PaymentCaptured`, `PaymentFailed`, `RefundIssued`
