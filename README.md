# E-Commerce Platform

> Managed by [WSO2 Software Engineering Platform](https://github.com/lakwarus/software-engineering-platform)

This repository contains everything: the business requirements that started the project, the domain model derived from them, the cell architecture, team ownership, and the source code that runs in production — all in one place, all traceable.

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
Tech Lead            AI Agent             Human Review
describes teams →    maps ownership   →   reviews & approves
                                               │
                                               ▼
                     AI Agent             Human Review
                     generates code   →   reviews & merges PR
                                               │
                                               ▼
                                    OpenChoreo auto-deploys
```

Every prompt, every generated spec, and every iteration lives in this repo as human-readable markdown.

## Stage status

| Stage | Version | Status | Approved by |
|---|---|---|---|
| [Requirements](./requirements/) | v2 | ✅ Approved | Sarah Chen |
| [Domain Model](./domain-model/) | v1 | ✅ Approved | Marcus Reid |
| [Architecture](./architecture/) | v1 | ✅ Approved | Priya Nair |
| [Teams & Access](./teams/) | v1 | 🔄 In review | — |
| Deploy | — | ⏳ Not started | — |

## Repository layout

```
requirements/          ← Business requirements (prompts + AI-generated specs)
  v1/  prompt.md + spec.md + agent-context.json    (superseded)
  v2/  prompt.md + spec.md + agent-context.json    (APPROVED ✓)

domain-model/          ← DDD bounded contexts, aggregates, events
  v1/
    model.md           overview with links
    context-map.md     relationship table
    events.md          all domain events
    bounded-contexts/  one .md per BC (YAML front-matter + prose)
    agent-context.json machine-readable summary
    (APPROVED ✓)

architecture/          ← Cell-based architecture for OpenChoreo
  v1/
    architecture.md    overview
    api-catalog.md     all APIs table
    cell-links.md      inter-cell dependency graph
    cells/             one .md per cell (YAML front-matter + prose)
    agent-context.json
    (APPROVED ✓)

teams/                 ← Teams & ownership mapping
  v1/
    ownership.md       teams, cell ownership, review policies, SLOs
    agent-context.json
    (IN REVIEW)

.github/CODEOWNERS     ← auto-generated from teams spec
context-graph.json     ← project-wide artifact index
project.json           ← project metadata

cells/                 ← Source code — one directory per cell
  catalog-cell/
    catalog-service/   Go  — /api/v1/products (org-internal)
    search-service/    Go  — /api/v1/search (org-internal)
    catalog-indexer/   TS  — event-handler
  order-cell/
    order-service/     TS  — /api/v1/orders (org-internal)
    cart-service/      TS  — /api/v1/cart (org-internal)
    promotion-service/ TS  — /api/v1/promotions (org-internal)
  payment-cell/
    payment-service/   Go  — /api/v1/payments (org-internal, mTLS)
    stripe-adapter/    TS  — ACL, cell-internal
    paypal-adapter/    TS  — ACL, cell-internal
  notification-cell/
    notification-service/ TS — event-handler
  identity-cell/
    identity-service/  TS  — /api/v1/auth (org-internal)
    profile-service/   TS  — /api/v1/profiles (org-internal)
  storefront-cell/
    storefront-web/    React SPA (public, internet-facing)
    storefront-bff/    TS  — GraphQL /graphql (public, internet-facing)

.choreo/project.yaml   ← OpenChoreo project definition
```

## Reading the spec files

Each stage directory contains:
- **`spec.md` / `model.md` / `architecture.md`** — human-readable prose, the authoritative source of truth
- **`bounded-contexts/*.md`** or **`cells/*.md`** — per-entity files with YAML front-matter (machine-parseable) and prose body (human-editable)
- **`agent-context.json`** — pre-computed summary for AI agents so they can load context without parsing all the markdown
- **`prompt.md`** — the original prompt the persona used
- **`metadata.json`** — version, status, reviewer, timestamp
