# Shopify Agent

This project is a structured research workspace for building a Shopify store.

The current approach is:

1. define the brand
2. choose or refine a product idea
3. analyze competitors
4. scan suppliers
5. keep all project state in repo-local files

## Project Structure

- [project-data/products/catalog.yml](/home/serj/dev/shopify_agent/project-data/products/catalog.yml): machine-readable product catalog
- [project-data/products/current-product.md](/home/serj/dev/shopify_agent/project-data/products/current-product.md): pointer to the selected product
- [project-data/products](/home/serj/dev/shopify_agent/project-data/products): per-product notes
- [product_reviews](/home/serj/dev/shopify_agent/product_reviews): saved product review outputs
- [brand_reviews](/home/serj/dev/shopify_agent/brand_reviews): saved brand-definition outputs
- [competitors_review](/home/serj/dev/shopify_agent/competitors_review): saved competitor overview outputs
- [supplier_review](/home/serj/dev/shopify_agent/supplier_review): saved supplier scan outputs
- [skills](/home/serj/dev/shopify_agent/skills): local Codex skills

## Tooling

### Browser MCP

This repo/session is set up to use a Firefox Playwright MCP server for browser automation.

Current MCP entry:

- server name: `firefox-playwright`
- command: `npx @playwright/mcp@latest --browser=firefox`

If Firefox is missing for Playwright, install it with:

```bash
npx @playwright/mcp install-browser firefox
```

This MCP is useful for:

- browsing Temu and other supplier sites
- inspecting Shopify admin UI flows
- manual web workflows that are hard to do through APIs alone

### Shopify Programmatic Access

Use [shopify-programmatic-access](/home/serj/dev/shopify_agent/skills/shopify-programmatic-access/SKILL.md).

Purpose:

- configure or verify browser MCP access
- create and install a Shopify custom app
- exchange client credentials for a short-lived Admin API token
- verify the real store `myshopifyDomain`
- prepare Admin GraphQL access for store operations

Important note:

- do not assume the admin URL slug is the same as the store domain
- verify the real `myshopifyDomain` through the Shopify API

## Flow

### 1. Brand Definition

Use [brand-definition](/home/serj/dev/shopify_agent/skills/brand-definition/SKILL.md).

Purpose:

- interview for audience, taste, and emotional promise
- define brand core and naming territory
- generate store-name options
- lightly screen names for obvious collisions

Typical output:

- brand core
- naming territory
- shortlist of names
- lightweight availability screen

### 2. Product Review

Use [shop-product-idea](/home/serj/dev/shopify_agent/skills/shop-product-idea/SKILL.md).

Purpose:

- generate new product ideas, or
- refine an existing catalog product into a sharper market angle

Typical output:

- product shortlist or framing shortlist
- recommendation
- next validation step

### 3. Competitor Review

Use [competitor-overview](/home/serj/dev/shopify_agent/skills/competitor-overview/SKILL.md).

Purpose:

- map the market
- compare competitors
- identify white space
- recommend a positioning angle

Typical output:

- market map
- competitor table
- market patterns
- white-space recommendation

### 4. Supplier Scan

Use [supplier-scan](/home/serj/dev/shopify_agent/skills/supplier-scan/SKILL.md).

Purpose:

- determine whether the offer is actually buildable
- compare suppliers or supply setups
- estimate economics
- recommend a fulfillment model

Typical output:

- supplier shortlist
- economics
- operational risks
- outreach questions
- complexity verdict

### 5. Shopify Operations Access

Use [shopify-programmatic-access](/home/serj/dev/shopify_agent/skills/shopify-programmatic-access/SKILL.md) before attempting API-driven store management.

Purpose:

- establish programmatic control of the store
- verify MCP/browser tooling
- verify Shopify Admin GraphQL access

Typical output:

- verified store domain
- token exchange status
- next operational API task

### 6. Shopify Product Setup

Use [shopify-product-setup](/home/serj/dev/shopify_agent/skills/shopify-product-setup/SKILL.md) when a chosen product needs to become a real Shopify listing.

Purpose:

- prepare the actual Shopify listing fields
- align pricing with the sourcing model
- verify shipping and fulfillment assumptions
- decide whether the product should stay draft or go live

Typical output:

- listing field recommendations
- pricing logic
- shipping and fulfillment setup summary
- publish verdict

## Shared State

Skills should prefer repo-local state over ad hoc memory.

Default source of truth:

- [project-data/products/catalog.yml](/home/serj/dev/shopify_agent/project-data/products/catalog.yml)

Resolution pattern:

1. use an explicitly named product if the user gives one
2. otherwise read the catalog
3. use `current_product_id` when needed
4. open the linked product note for detail

## Suggested Prompts

Review an existing catalog product:

```text
Use $shop-product-idea at /home/serj/dev/shopify_agent/skills/shop-product-idea to review the existing catalog product `compact-usb-c-portable-monitor` in refinement mode.
```

Run brand definition and naming:

```text
Use $brand-definition at /home/serj/dev/shopify_agent/skills/brand-definition to define the brand for this project, generate store names, and check lightweight availability.
```

Run competitor review for the current product:

```text
Use $competitor-overview at /home/serj/dev/shopify_agent/skills/competitor-overview to build a competitor overview for the current product.
```

Run supplier scan for the current product:

```text
Use $supplier-scan at /home/serj/dev/shopify_agent/skills/supplier-scan to scan suppliers for the current product.
```

Set up Shopify programmatic access:

```text
Use $shopify-programmatic-access at /home/serj/dev/shopify_agent/skills/shopify-programmatic-access to verify browser MCP access, Shopify custom app installation, and Admin GraphQL API access for this store.
```

Prepare a Shopify product for launch:

```text
Use $shopify-product-setup at /home/serj/dev/shopify_agent/skills/shopify-product-setup to prepare a chosen product for Shopify, including listing fields, pricing, shipping assumptions, and publish readiness.
```
