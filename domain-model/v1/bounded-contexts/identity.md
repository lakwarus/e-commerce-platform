---
id: bc-identity
name: Identity
subdomain: supporting
aggregates:
  - Customer
exposedEvents:
  - evt-customer-registered
consumedEvents: []
---

# Identity

Manages customer accounts, authentication, and staff roles.

## Ubiquitous Language

- **Customer** — An external user who can place orders.
- **Staff** — An internal user with administrative permissions.

## Aggregates

### Customer

Account for an external buyer.

- Root entity: `Customer`
- Entities: `Address`
- Value objects: `Email`, `PasswordHash`
- Commands: `Register`, `VerifyEmail`, `ChangePassword`

**Events:** `CustomerRegistered`
