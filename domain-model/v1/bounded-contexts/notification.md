---
id: bc-notification
name: Notification
subdomain: generic
aggregates:
  - Notification
exposedEvents:
  - evt-notification-sent
consumedEvents:
  - evt-order-placed
  - evt-order-shipped
  - evt-payment-failed
  - evt-customer-registered
---

# Notification

Purely event-driven — reacts to domain events and dispatches email/SMS.

## Ubiquitous Language

- **Template** — A reusable message body with placeholders.
- **Channel** — The transport: email, SMS, push.

## Aggregates

### Notification

A single outbound message.

- Root entity: `Notification`
- Value objects: `Channel`, `TemplateRef`
- Commands: `Send`, `Retry`

**Events:** `NotificationSent`
