---
id: cell-payment
name: Payment Cell
boundedContextRef: bc-payment
components:
  - comp-payment-svc
  - comp-stripe-adapter
  - comp-paypal-adapter
orgInternalApis:
  - Payments API
---

# Payment Cell

Wraps third-party gateways (Stripe, PayPal) behind an anti-corruption layer.

## Components

### payment-service
- Type: `service`  ·  Language: `go`

Authorizes, captures, and refunds payments.

**Exposed APIs:**

- **`Payments API`** `REST` · `/api/v1/payments` · visibility: `org-internal` · auth: `mtls`

### stripe-adapter
- Type: `service`  ·  Language: `typescript`

ACL adapter for Stripe. Cell-internal only.

### paypal-adapter
- Type: `service`  ·  Language: `typescript`

ACL adapter for PayPal. Cell-internal only.
