# API Catalog

| Cell | Component | API | Protocol | Path | Visibility | Auth |
| --- | --- | --- | --- | --- | --- | --- |
| Storefront | storefront-bff | Storefront BFF API | GraphQL | /graphql | public | jwt |
| Catalog | catalog-service | Products API | REST | /api/v1/products | org-internal | jwt |
| Catalog | catalog-service | Inventory API | REST | /api/v1/inventory | org-internal | jwt |
| Catalog | search-service | Search API | REST | /api/v1/search | org-internal | jwt |
| Order | order-service | Orders API | REST | /api/v1/orders | org-internal | jwt |
| Order | order-service | Order Events | AsyncAPI | — | org-internal | none |
| Order | cart-service | Cart API | REST | /api/v1/cart | org-internal | jwt |
| Order | promotion-service | Promotions API | REST | /api/v1/promotions | org-internal | jwt |
| Payment | payment-service | Payments API | REST | /api/v1/payments | org-internal | mtls |
| Payment | stripe-adapter | — | — | — | cell-internal | — |
| Payment | paypal-adapter | — | — | — | cell-internal | — |
