---
id: cell-storefront
name: Storefront Cell
boundedContextRef: bc-storefront
components:
  - comp-storefront-web
  - comp-storefront-bff
publicApis:
  - Storefront BFF API
---

# Storefront Cell

Customer-facing web application and its backend-for-frontend. The only cell that exposes a public API to the internet.

## Components

### storefront-web
- Type: `web-app`  ·  Language: `typescript`

React SPA served to the browser. All data fetching goes through storefront-bff's GraphQL API.

### storefront-bff
- Type: `service`  ·  Language: `typescript`

BFF that aggregates Catalog, Order, and Cart APIs for the storefront SPA.

**Exposed APIs:**

- **`Storefront BFF API`** `GraphQL` · `/graphql` · visibility: `public` · auth: `jwt` — Public GraphQL entry point for the SPA and external consumers.
