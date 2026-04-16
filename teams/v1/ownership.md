# Teams & Ownership

## Teams

### Catalog Squad

Owns product catalog, search, and inventory.

- Slack: `#catalog-squad`
- On-call: `catalog-oncall`
- Members:
  - **Ishara Perera** (`ishara`) — admin
  - **Nimal Silva** (`nimal`) — developer
  - **Claude Code Agent** (`ai-coder`) — developer

### Checkout Squad

Owns cart, order lifecycle, and promotions.

- Slack: `#checkout-squad`
- On-call: `checkout-oncall`
- Members:
  - **Sarah Chen** (`sarah`) — admin
  - **Raj Kumar** (`raj`) — developer
  - **Claude Code Agent** (`ai-coder`) — developer

### Payments Squad

Owns payment gateways and financial integrations.

- Slack: `#payments`
- On-call: `payments-oncall`
- Members:
  - **Priya Nair** (`priya`) — admin
  - **Alex Okafor** (`alex`) — developer

### Platform Squad

Owns identity, notification, and shared infra.

- Slack: `#platform`
- Members:
  - **Marcus Reid** (`marcus`) — admin
  - **Lena Weiss** (`lena`) — developer
  - **Claude Code Agent** (`ai-coder`) — developer

### Storefront Squad

Owns the customer-facing web app and BFF.

- Slack: `#storefront`
- Members:
  - **Tom Yamada** (`tom`) — admin
  - **Claude Code Agent** (`ai-coder`) — developer

## Cell Ownership

### `cell-catalog` → Catalog Squad

- OpenChoreo project: `ecommerce-catalog`
- SLO: 99.9% · p99 ≤ 250ms
- Components:
  - `catalog-service` → assignee `ai-coder` · policy _ai-proposes-human-approves_ · min reviewers 1
  - `search-service` → assignee `nimal` · policy _ai-proposes-human-approves_ · min reviewers 1
  - `catalog-indexer` → assignee `ai-coder` · policy _ai-proposes-human-approves_ · min reviewers 1

### `cell-order` → Checkout Squad

- OpenChoreo project: `ecommerce-order`
- SLO: 99.95% · p99 ≤ 300ms
- Components:
  - `order-service` → assignee `raj` · policy _ai-proposes-human-approves_ · min reviewers 2
  - `cart-service` → assignee `ai-coder` · policy _ai-proposes-human-approves_ · min reviewers 1
  - `promotion-service` → assignee `raj` · policy _human-only_ · min reviewers 2

### `cell-payment` → Payments Squad

- OpenChoreo project: `ecommerce-payment`
- SLO: 99.99% · p99 ≤ 400ms
- Components:
  - `payment-service` → assignee `alex` · policy _human-only_ · min reviewers 2
  - `stripe-adapter` → assignee `alex` · policy _human-only_ · min reviewers 2
  - `paypal-adapter` → assignee `alex` · policy _human-only_ · min reviewers 2

### `cell-notification` → Platform Squad

- OpenChoreo project: `ecommerce-notification`
- Components:
  - `notification-service` → assignee `ai-coder` · policy _ai-proposes-human-approves_ · min reviewers 1

### `cell-identity` → Platform Squad

- OpenChoreo project: `ecommerce-identity`
- SLO: 99.99% · p99 ≤ 200ms
- Components:
  - `identity-service` → assignee `marcus` · policy _human-only_ · min reviewers 2
  - `profile-service` → assignee `lena` · policy _ai-proposes-human-approves_ · min reviewers 1

### `cell-storefront` → Storefront Squad

- OpenChoreo project: `ecommerce-storefront`
- Components:
  - `storefront-web` → assignee `ai-coder` · policy _ai-proposes-human-approves_ · min reviewers 1
  - `storefront-bff` → assignee `tom` · policy _ai-proposes-human-approves_ · min reviewers 1

## CODEOWNERS

```
# CODEOWNERS — auto-generated from Teams & Ownership stage
cells/catalog-cell/       @lakwarus/team-catalog
cells/order-cell/         @lakwarus/team-checkout
cells/payment-cell/       @lakwarus/team-payments
cells/notification-cell/  @lakwarus/team-platform
cells/identity-cell/      @lakwarus/team-platform
cells/storefront-cell/    @lakwarus/team-storefront
```
