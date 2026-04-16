---
id: bc-catalog
name: Catalog
subdomain: core
aggregates:
  - Product
  - Inventory
exposedEvents:
  - evt-product-published
  - evt-price-changed
  - evt-stock-reserved
  - evt-stock-depleted
consumedEvents:
  - evt-order-placed
---

# Catalog

Owns products, categories, SKUs, and inventory levels. Source of truth for what is sellable.

## Ubiquitous Language

- **Product** — A sellable item with a SKU, price, and inventory count.
- **SKU** — Stock-Keeping Unit — unique identifier per variant.
- **Category** — A taxonomy node used for browsing and search facets.

## Aggregates

### Product

Aggregate root for a catalog item and its variants.

- Root entity: `Product`
- Entities: `ProductVariant`, `PriceBook`
- Value objects: `Money`, `SKU`, `CategoryPath`
- Commands: `CreateProduct`, `UpdatePrice`, `ArchiveProduct`

**Events:** `ProductPublished`, `PriceChanged`

### Inventory

Tracks on-hand and reserved quantities per SKU.

- Root entity: `InventoryItem`
- Value objects: `Quantity`, `Warehouse`
- Commands: `Reserve`, `Release`, `Adjust`

**Events:** `StockReserved`, `StockDepleted`
