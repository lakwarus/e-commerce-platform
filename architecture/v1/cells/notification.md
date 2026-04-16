---
id: cell-notification
name: Notification Cell
boundedContextRef: bc-notification
components:
  - comp-notification-svc
---

# Notification Cell

Purely event-driven — reacts to domain events and dispatches email/SMS/push notifications.

## Components

### notification-service
- Type: `event-handler`  ·  Language: `typescript`

Listens to OrderPlaced, OrderShipped, PaymentFailed, CustomerRegistered events and dispatches notification messages via configured channels.
