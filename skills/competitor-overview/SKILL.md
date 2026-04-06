---
name: competitor-overview
description: Build a practical competitor overview for a product, niche, or Shopify concept. Use when Codex needs to map direct and indirect competitors, compare offers and messaging, mine reviews, and identify positioning gaps, pricing opportunities, and a differentiated angle before launch.
---

# Competitor Overview

## Overview

Use this skill to turn a vague request like "analyze competitors for this product" into a decision-oriented market map. Focus on what the user can do with the findings: choose a positioning angle, shape the offer, and avoid copying a crowded commodity listing.

## Workflow

### 1. Resolve the product context

Prefer an explicit product from the user. If they refer to "the current product" or do not restate the product, look for a local catalog first.

Default catalog path:

- `project-data/products/catalog.yml`

Resolution order:

- use the exact product named by the user when provided
- otherwise read the default catalog path or a user-provided catalog path
- if `current_product_id` exists, use that product
- open the product's `primary_note` when present before asking more questions

If no product can be resolved, ask for the missing product context briefly.

### 2. Clarify the target

Ask only for the minimum missing context. Prefer 2-4 questions.

Cover:

- exact product or product concept
- target geography
- intended customer segment if known
- whether the user wants a quick scan or a deeper teardown

If the user already has a product recommendation, use that as the center of the overview.

### 3. Define the competitor frame

Separate the market into useful buckets. Do not treat every seller as the same kind of competitor.

Default buckets:

- marketplace commodity sellers
- branded Shopify or DTC stores
- broader category brands
- creator-led or niche specialist brands

Adjust the buckets if the product category needs something else.

### 4. Build the competitor set

Find 8-12 relevant competitors when possible.

Include a mix of:

- direct product-level competitors
- strong substitutes
- premium and budget offers
- at least a few brands with visible traction or strong positioning

Exclude irrelevant giants unless they materially shape buyer expectations.

### 5. Analyze each competitor

For each serious competitor, collect:

- brand and URL
- product name
- target customer
- core promise
- price band
- bundle contents
- shipping or guarantee claims
- key differentiators
- messaging style
- creative style
- social proof or review signal
- obvious weakness

Do not just describe the site. Extract the commercial logic.

### 6. Break down the market patterns

Look across the set and summarize:

- repeated positioning themes
- repeated claims
- repeated price anchors
- offer structures
- common bundle logic
- common creative patterns
- common review complaints or objections

The goal is to identify what the category trains buyers to expect.

### 7. Mine for white space

Use the matrix in [competitor-matrix.md](./references/competitor-matrix.md).

End with:

- what most competitors are doing
- what they are doing badly
- what is underserved
- the best opening for the user's offer

Do not force a fake gap. A "white space" only counts if it is both believable and commercially useful.

### 8. Recommend the angle

Recommend:

- the best positioning angle
- an offer direction
- a pricing direction
- a landing page message hierarchy
- the next thing to validate

Tie the recommendation to the actual evidence you found.

## Output Format

Use this structure unless the user asks for something else:

Default save location:

- `competitors_review/<product-id>-competitor-overview-YYYY-MM-DD.md`

### Market Map

Group competitors by bucket and explain why each bucket matters.

### Competitor Table

Present a compact table or bullet matrix for the main competitors.

### Market Patterns

Summarize the dominant themes in positioning, pricing, offers, and creative.

### Review And Objection Signals

List the recurring complaints, trust blockers, and expectation gaps.

### White Space

State:

- what everyone is doing
- what few are doing well
- the best opening

### Recommendation

Give one concrete angle with supporting rationale.

## Operating Rules

- Treat `project-data/products/catalog.yml` as the default local source of truth when present.
- Save finished overviews under `competitors_review/` by default unless the user asks for a different path.
- Use the resolved product id in the filename when available.
- Prefer primary sources and current evidence.
- Optimize for decision-making, not exhaustive cataloging.
- Distinguish direct competitors from substitutes.
- Separate observed facts from inference.
- Avoid superficial comparisons like "their site looks nice."
- Focus on positioning, offer structure, and buyer psychology.
