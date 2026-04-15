# E-Commerce Platform

> Managed by [SEP — Software Engineering Platform](https://github.com/lakwarus/software-eng-platform)

This repository contains everything: the business requirements that started the project, the domain model derived from them, the cell architecture, and the source code that runs in production — all in one place, all traceable.

## How the workflow works

```
Business User        AI Agent             Human Review
─────────────        ────────             ────────────
writes prompt   →    generates spec   →   reviews & approves
                                               │
                                               ▼
Domain Expert        AI Agent             Human Review
writes guidance →    generates DDD    →   reviews & approves
                                               │
                                               ▼
Architect            AI Agent             Human Review
writes guidance →    generates cells  →   reviews & approves
                                               │
                                               ▼
                     AI Agent             Human Review
                     generates code   →   reviews & merges PR
                                               │
                                               ▼
                                    OpenChoreo auto-deploys
```

Every prompt and every generated spec lives in this repo at the top level.

## Stage status

| Stage | Version | Status | Approved by |
|---|---|---|---|
| [Requirements](./requirements/) | v2 | ✅ Approved | Sarah Chen |
| [Domain Model](./domain-model/) | v1 | ✅ Approved | Marcus Reid |
| [Architecture](./architecture/) | v1 | 🔄 In review | Priya Nair |
| Repository manifest | — | ⏳ Not started | — |
| Deploy | — | ⏳ Not started | — |

## Repository layout

```
requirements/          ← Business requirements (prompts + AI-generated specs)
  v1/  prompt + spec + status    (superseded)
  v2/  prompt + spec + status    (APPROVED ✓)

domain-model/          ← DDD bounded contexts, aggregates, events
  v1/  prompt + model + status   (APPROVED ✓)

architecture/          ← Cell-based architecture for OpenChoreo
  v1/  prompt + architecture + status  (in review)

context-graph.json     ← Project-wide artifact index (used by AI agents)
project.json           ← Project metadata

cells/                 ← Source code — one directory per cell
  catalog-cell/
    catalog-service/   Go  — /api/v1/products (public), /api/v1/inventory (org-internal)
    search-service/    Go  — /api/v1/search (public)
    catalog-indexer/   TS  — event-handler
  order-cell/
    order-service/     TS  — /api/v1/orders (public)
    cart-service/      TS  — /api/v1/cart (public)
    promotion-service/ TS  — /api/v1/promotions (org-internal)
  payment-cell/
    payment-service/   Go  — /api/v1/payments (org-internal, mTLS)
    stripe-adapter/    TS  — ACL, cell-internal
    paypal-adapter/    TS  — ACL, cell-internal
  notification-cell/
    notification-service/ TS — event-handler
    template-service/     TS — cell-internal
  identity-cell/
    identity-service/  TS  — /api/v1/auth (public)
    profile-service/   TS  — /api/v1/profiles (org-internal)
  storefront-cell/
    storefront-web/    React SPA (public)
    storefront-bff/    TS  — GraphQL (cell-internal)

.choreo/project.yaml   ← OpenChoreo project definition
```

## Reading the context graph

`context-graph.json` is the machine-readable index of every artifact. Each node has an `agentContext` field — a pre-computed summary that AI agents can inject into their prompts without parsing every raw file. The `currentApproved` object points to the latest approved node per stage.
