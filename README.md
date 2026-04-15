# E-Commerce Platform

> Generated and managed by [SEP — Software Engineering Platform](https://github.com/lakwarus/software-eng-platform)

A spec-driven e-commerce platform. Every design decision — from business requirements through domain modelling and cell architecture to deployed code — is captured in this repository.

## How this repo is structured

```
.sep/                        # SEP platform artifacts (prompts, specs, context graph)
│
├── context-graph.json        ← The project's full context graph (start here)
├── project.json              ← Project metadata
│
├── requirements/
│   ├── current.json          ← Pointer to the approved version
│   ├── v1/  prompt + spec + metadata   (superseded)
│   └── v2/  prompt + spec + metadata   (APPROVED ✓)
│
├── domain-model/
│   ├── current.json
│   └── v1/  prompt + model + metadata  (APPROVED ✓)
│
└── architecture/
    ├── current.json
    └── v1/  prompt + architecture + metadata  (in review)

cells/                       # Source code — one directory per cell, one per component
│
├── catalog-cell/
│   ├── catalog-service/     Go  — REST (public): /api/v1/products, /api/v1/inventory
│   ├── search-service/      Go  — REST (public): /api/v1/search
│   └── catalog-indexer/     TS  — event-handler (ProductPublished, ProductArchived)
│
├── order-cell/
│   ├── order-service/       TS  — REST (public): /api/v1/orders
│   ├── cart-service/        TS  — REST (public): /api/v1/cart
│   └── promotion-service/   TS  — REST (org-internal): /api/v1/promotions
│
├── payment-cell/
│   ├── payment-service/     Go  — REST (org-internal, mTLS): /api/v1/payments
│   ├── stripe-adapter/      TS  — ACL, cell-internal
│   └── paypal-adapter/      TS  — ACL, cell-internal
│
├── notification-cell/
│   ├── notification-service/ TS — event-handler (order + catalog events)
│   └── template-service/     TS — cell-internal
│
├── identity-cell/
│   ├── identity-service/    TS  — REST (public): /api/v1/auth
│   └── profile-service/     TS  — REST (org-internal): /api/v1/profiles
│
└── storefront-cell/
    ├── storefront-web/      React SPA (public)
    └── storefront-bff/      TS  — GraphQL (cell-internal)

.choreo/
└── project.yaml             ← OpenChoreo project definition
```

## Stage status

| Stage | Version | Status |
|---|---|---|
| Business Requirements | v2 | ✅ Approved |
| Domain Model (DDD) | v1 | ✅ Approved |
| Cell Architecture | v1 | 🔄 In review |
| Repository manifest | — | Not started |
| Deploy | — | Not started |

## Reading the context graph

The file `.sep/context-graph.json` is the authoritative index of all design artifacts. Each node contains an `agentContext` field — a pre-computed summary designed to be injected into AI agent prompts without loading every raw spec file.

**To get context for a specific stage**, read the node whose id matches `currentApproved.<stage>` in the graph.

## OpenChoreo deployment

Each component directory under `cells/` contains a `.choreo/component.yaml` defining its type, build preset, endpoints, and network visibility. Pushing to `main` triggers OC to build and deploy all changed components.
