---
id: cell-catalog
name: Catalog Cell
boundedContextRef: bc-catalog
components:
  - comp-catalog-svc
  - comp-search-svc
  - comp-catalog-indexer
orgInternalApis:
  - Products API
  - Inventory API
  - Search API
---

# Catalog Cell

Owns the product catalog, categories, search, and inventory levels.

## Components

### catalog-service
- Type: `service`  ·  Language: `go`

Core CRUD for products, categories, and SKUs.

**Exposed APIs:**

- **`Products API`** `REST` · `/api/v1/products` · visibility: `org-internal` · auth: `jwt`
- **`Inventory API`** `REST` · `/api/v1/inventory` · visibility: `org-internal` · auth: `jwt`

### search-service
- Type: `service`  ·  Language: `go`

Full-text search over the catalog.

**Exposed APIs:**

- **`Search API`** `REST` · `/api/v1/search` · visibility: `org-internal` · auth: `jwt`

### catalog-indexer
- Type: `event-handler`  ·  Language: `typescript`

Listens to product/inventory events and updates the search index.
