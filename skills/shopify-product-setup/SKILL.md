---
name: shopify-product-setup
description: Prepare a Shopify product for launch or pilot sale. Use when Codex needs to turn an existing product idea or sourced item into a concrete Shopify listing with title, description, pricing logic, tags, inventory assumptions, shipping setup checks, fulfillment model, and publish readiness criteria.
---

# Shopify Product Setup

## Overview

Use this skill when a product is already chosen and the next step is operational execution inside Shopify. The goal is not just to write product copy. The goal is to make the product actually sellable under the current business model.

This skill is especially useful for pilot SKUs where fulfillment is manual and shipping promises must stay honest.

For live Shopify inspection or mutation, this skill depends on [shopify-programmatic-access](../shopify-programmatic-access/SKILL.md) being completed first. If store API access is not available, use this skill in offline planning mode only.

## Workflow

### 1. Resolve the product and store context

Prefer local project state first.

Default sources:

- `project-data/products/catalog.yml`
- linked product note
- relevant competitor review
- relevant supplier review

Also gather:

- current store name
- current target market
- fulfillment model
- shipping constraints

If Shopify Admin API access is available, inspect the current listing before changing anything.

If Shopify Admin API access is not available:

- do not pretend the live store state is known
- work from local notes and stated assumptions only
- label the output as offline planning mode

### 2. Classify the operating model

Decide which model the SKU uses:

- local stock
- manual dropshipping
- app-based dropshipping
- direct supplier fulfillment

For pilot SKUs, make the fulfillment model explicit because it affects:

- delivery promise
- inventory behavior
- pricing buffer
- returns policy

### 3. Prepare the listing fields

Draft or refine:

- title
- description
- product type
- vendor
- collection
- tags
- SKU
- inventory assumptions
- weight
- country of origin

Avoid copying supplier listing copy verbatim.

### 4. Set pricing logic

Do not set price arbitrarily.

Build price from:

- source cost
- shipping cost
- risk buffer
- support/refund buffer
- target margin

If exact cost is unknown, state the estimate and keep the product in draft until confirmed.

### 5. Verify shipping readiness

Check:

- target market
- delivery profile state
- shipping rate logic
- written shipping promise

Do not publish a product if the store shipping configuration contradicts the product’s actual fulfillment reality.

If API access is not available, convert this step into a readiness check based on assumptions and explicitly call out what still must be verified in Shopify.

### 6. Verify publish readiness

Use the checklist in [publish-checklist.md](./references/publish-checklist.md).

Before publish, confirm:

- listing fields are coherent
- shipping policy matches actual delivery expectations
- returns wording is realistic
- inventory is intentional
- product status should be `draft` or `active` for a clear reason

### 7. Recommend the next operational action

End with one of:

- keep in draft
- publish as pilot SKU
- publish only after shipping fix
- reject as operationally unready

## Output Format

Use this structure unless the user asks for something else:

### Product Setup Summary

State the product, fulfillment model, market, and current Shopify state.

If running without API access, clearly mark the current Shopify state as unverified.

### Listing Fields

Provide the final recommended Shopify field values.

### Pricing Logic

Show how the price should be reasoned about.

### Shipping And Fulfillment

State the delivery promise, market scope, and operational model.

### Publish Verdict

State whether the product should remain draft or go live.

## Operating Rules

- Use local project state before inventing product context.
- Use [shopify-programmatic-access](../shopify-programmatic-access/SKILL.md) first for any live store read or write.
- Treat manual-fulfillment pilot SKUs differently from long-term flagship products.
- Keep shipping promises honest.
- Prefer `draft` over a sloppy public listing.
- Do not publish just because the store exists.
