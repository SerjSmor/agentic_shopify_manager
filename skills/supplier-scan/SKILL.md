---
name: supplier-scan
description: Find, compare, and validate suppliers for a product or bundle before launch. Use when Codex needs to turn a chosen product idea into an operational supply plan by scanning suppliers, estimating landed costs and margins, identifying quality and shipping risks, and recommending a fulfillment model and next outreach steps.
---

# Supplier Scan

## Overview

Use this skill after product selection and preferably after competitor review. The goal is not just to list suppliers. The goal is to decide whether the target offer is actually buildable, at what quality and margin, and with what operational complexity.

## Workflow

### 1. Resolve the product context

Prefer an explicit product from the user. If they refer to "the current product" or omit the product, use local project state first.

Default catalog path:

- `project-data/products/catalog.yml`

Resolution order:

- use the exact product named by the user when provided
- otherwise read the default catalog path or a user-provided catalog path
- if `current_product_id` exists, use that product
- open the product's `primary_note` when present before asking more questions

If no product can be resolved, ask for the missing product context briefly.

### 2. Pull upstream context

Before scanning suppliers, gather any existing context that narrows the spec.

Useful upstream inputs:

- product selection output
- competitor overview output
- bundle concept
- target price band
- positioning angle
- review complaints to avoid

Default competitor review location:

- `competitors_review/`

Try to find the most relevant competitor review automatically before asking the user for one.

Resolution order:

- use a competitor review path explicitly provided by the user
- otherwise, if the resolved product has an ID, look in `competitors_review/` for files whose names include that product ID
- if multiple matching files exist, prefer the newest dated file
- if no product-ID match exists, look for the newest competitor review whose title or contents clearly match the resolved product name or short name
- if nothing relevant is found, continue without it and say so briefly

If a relevant competitor review is found, read it and use it to define what the supplier must support.

Examples:

- no-drill adhesive quality
- minimalist aesthetic
- complete kit rather than loose parts
- customization or packaging coherence

### 3. Define the sourcing spec

Turn the chosen product into a sourcing brief.

Capture:

- exact item or component list
- required materials or quality level
- acceptable price range
- target landed cost range
- acceptable shipping window
- customization needs
- packaging needs
- whether a single supplier or multi-supplier kit is acceptable

If the product is really a kit, say so explicitly and scan for both:

- single suppliers that can support the whole kit
- multi-supplier setups when one supplier cannot

### 4. Build the supplier set

Find a practical set of candidate suppliers. Prefer suppliers that could realistically support the launch stage.

For each supplier, collect:

- supplier name
- platform and URL
- exact product or component match
- MOQ
- unit cost
- shipping cost or shipping method
- handling or lead time
- customization options
- packaging options
- quality signals
- likely red flags

Do not confuse listing pages with supplier validation. Be careful about claims that have not been verified.

### 5. Compare for buildability

Use the matrix in [supplier-matrix.md](./references/supplier-matrix.md).

Score suppliers or supplier setups against:

- product fit
- quality confidence
- landed cost viability
- shipping feasibility
- customization fit
- operational simplicity
- responsiveness confidence
- overall risk

The best answer may be a supply setup, not a single supplier.

Required complexity verdict:

- `single-supplier viable`
- `multi-supplier but acceptable`
- `too operationally complex for current stage`

Do not skip this verdict. It is a core decision output of the scan.

### 6. Model economics

Estimate:

- unit cost
- shipping cost
- packaging cost
- landed cost range
- likely selling price range
- rough gross margin range

State clearly when numbers are estimated from public listings rather than confirmed by outreach.

### 7. Recommend a fulfillment model

Recommend one of:

- manual fulfillment first
- app-based integration
- direct supplier relationship
- multi-supplier kit assembly

Base the recommendation on the product, order volume assumptions, and complexity.

For an early-stage store, default toward simpler operations unless the differentiation depends on a more custom setup.

### 8. Prepare outreach

Produce a supplier outreach checklist and the key questions to send.

Cover:

- sample availability
- real MOQ flexibility
- lead times
- packaging options
- private labeling or custom inserts
- defect handling
- shipping methods and tracking
- bundle assembly support if relevant

### 9. Recommend a next step

End with one clear recommendation:

- proceed to outreach
- proceed to sampling
- revise the offer spec
- reject the product on operational grounds

Tie the recommendation to the actual evidence gathered.

### 10. Save the analysis

After presenting the recommendation, save the analysis to a file by default.

Default save path:

- `supplier_review/<product-id>-supplier-review-<date>.md`

Where `<date>` should use a clear local date stamp such as `2026-04-01`.

Use the resolved product ID from the catalog when available. If no stable product ID exists, create a short hyphen-case slug from the product name.

Rules:

- Use the default path unless the user gives a custom path
- If the user gives a custom path, use that path instead
- Tell the user where the file was saved
- When saving, keep the output structured and readable in Markdown
- If the target path is outside the writable workspace, request permission before writing

## Output Format

Use this structure unless the user asks for something else:

### Product Spec To Source

State the product or bundle specification used for the scan.

### Supplier Shortlist

Present the best suppliers or supply setups with a one-line verdict each.

### Economics

Summarize landed cost and margin estimates with caveats.

### Operational Risks

List the main quality, shipping, packaging, and complexity risks.

### Fulfillment Model

Recommend how the future shop should connect to the supplier setup.

### Outreach Questions

List the questions to send to shortlisted suppliers.

### Recommendation

Give a clear go / no-go style conclusion and the next validation step.

### Complexity Verdict

State one of the required complexity verdicts and explain the deciding factors in 2-5 bullets.

## Save Format

When the analysis is written to a file, default to this structure unless the user asks for another format:

### Product Spec To Source

State the sourcing spec clearly enough that it can be reused.

### Supplier Shortlist

List the top suppliers or supply setups with their verdicts.

### Economics

Summarize estimated landed cost and margin ranges with caveats.

### Operational Risks

List the primary risks and unknowns.

### Fulfillment Model

State the recommended fulfillment model and why.

### Outreach Questions

List the questions to send to shortlisted suppliers.

### Recommendation

Give the final recommendation and the next validation step.

### Complexity Verdict

Record the required complexity verdict and the main reason it matters.

## Operating Rules

- Treat `project-data/products/catalog.yml` as the default local source of truth when present.
- Use competitor review output as upstream context whenever available.
- Prefer the most relevant file in `competitors_review/` automatically when the user does not specify a competitor review path.
- Optimize for operational viability, not just low unit price.
- Separate observed supplier facts from assumptions.
- Prefer suppliers that can support the chosen angle, not just any listing that matches the category.
- Be explicit when public listing data is insufficient and outreach is required.
- Do not write files silently. Confirm whether the user wants a custom save location before using the default path.
