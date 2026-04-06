---
name: shop-product-idea
description: Find and validate product ideas for a Shopify dropshipping shop. Use when Codex needs to help a user choose what to sell, narrow a niche, compare candidate products, or research demand and commercial viability before building or automating the store.
---

# Shop Product Idea

## Overview

Use this skill to turn a vague shop concept into a ranked shortlist of viable product ideas. Start with a short interview, then do evidence-based research, then recommend one direction with explicit tradeoffs.

This skill also supports refining an existing catalog product. In that mode, do not restart ideation from zero. Reframe the product, test sharper positioning hypotheses, and decide whether the product deserves deeper work.

## Workflow

### 1. Check existing project state

Before starting from scratch, look for existing local product state.

Default catalog path:

- `project-data/products/catalog.yml`

If the catalog exists:

- read it first
- identify the current selected product and backups
- use that context to avoid repeating work
- if the user asks to continue prior research, open the selected product note and relevant backups

Do not silently overwrite an existing selected product. If the skill now recommends a different product, call that out explicitly.

### 2. Run a short intake

Ask only the minimum needed to steer research. Prefer 3-5 questions, not a long questionnaire.

If the user asks to review an existing catalog product instead of generating new ideas, switch to refinement mode.

In refinement mode, ask only what is needed to sharpen the angle:

- who the product is really for
- what job it actually does in the user's life
- whether the size / form factor is an advantage or a compromise
- which market framing should be tested first

Examples:

- "minimalist desk companion"
- "secondary screen for small desks"
- "travel-friendly second screen"

Cover these topics:

- target geography
- budget level for testing
- acquisition preference: paid, organic, or both
- constraints: shipping, regulation, fragility, seasonality, brand fit
- user strengths or unfair advantages: audience, domain knowledge, content skills, supply access

If the user does not know, make pragmatic defaults and say so briefly.

### 3. Define the search frame

Turn the intake into a concrete search frame:

- allowed product types
- excluded product types
- target price band
- target gross margin profile
- customer pain points or buyer motivations
- likely traffic model

In refinement mode, define a narrower positioning frame instead of a blank search frame.

Capture:

- candidate framings
- target audience hypotheses
- core use case or job-to-be-done
- reasons the product may be meaningfully better in this frame
- kill criteria that would stop further work

Examples of useful kill criteria:

- the niche angle is too weak to escape commodity competition
- support / compatibility burden is too high for the current stage
- the product's main feature is actually a compromise versus larger mainstream alternatives

For a new dropshipping shop, default toward products with:

- clear consumer pain or strong desire
- visually demonstrable value
- low breakage risk
- low regulatory risk
- reasonable shipping size and weight
- room for healthy contribution margin

Avoid defaulting to saturated commodity products unless the user has a strong angle.

### 4. Generate candidate ideas

Produce 10-20 candidate product ideas first. Mix:

- painkiller products
- identity or hobby products
- convenience/problem-solving products
- giftable products
- consumable or repeat-purchase adjacent ideas when relevant

Do not stop at generic niches like "pet products" or "fitness." Push to product-level ideas such as a specific organizer, tool, accessory, or bundle concept.

In refinement mode, do not generate a new product list. Generate 3-6 framing hypotheses for the existing product instead.

### 5. Filter to a serious shortlist

Reduce the list to 3-5 candidates using fast elimination. Drop candidates that obviously fail on:

- weak differentiation
- poor shipping profile
- low expected margin
- likely refund/quality issues
- unclear audience targeting
- heavy compliance or IP risk

In refinement mode, reduce the framing hypotheses to 1-3 serious angles.

### 6. Research each shortlisted candidate

Use available research tools. Prefer primary data and current signals.

Research sources to use when available:

- Google Trends for directional interest and seasonality
- Google Keyword Planner for keyword demand and commercial intent
- Meta Audience or ad planning surfaces for audience size and targeting shape
- marketplace and competitor scans for pricing, offer structure, review complaints, and creative patterns

If a tool is unavailable in the current environment, state that and use the closest reliable substitute instead of blocking.

For each candidate, gather:

- demand signals
- seasonality
- customer intent
- competitive density
- price bands
- likely gross margin shape
- shipping and operational risk
- creative angle potential
- obvious reasons it may fail

Treat "popular" and "good business" as separate questions.

In refinement mode, research the shortlisted angles rather than new product candidates.

Try to answer:

- who specifically benefits from this framing
- whether the product's unusual traits help or hurt in this frame
- whether the angle has enough clarity to support marketing
- whether support / operational burden makes the idea unattractive anyway

### 7. Score with a business lens

Use the rubric in [product-scorecard.md](./references/product-scorecard.md).

Score each shortlisted candidate against:

- demand
- commercial intent
- margin potential
- shipping simplicity
- competition intensity
- creative/demo potential
- repeatability or expansion potential
- operational risk

Explain the score, not just the number.

### 8. Recommend one direction

Finish with:

- the best product idea now
- 2 backup ideas
- why the winner fits the user's constraints
- what would need to be true for the idea to work
- the largest risk to validate next

Do not present a false sense of certainty. Call out where the conclusion is inference rather than verified fact.

In refinement mode, the recommendation may be:

- advance one specific framing
- keep the product in research but not advance yet
- reject the product for now

### 9. Offer to save the analysis

After presenting the recommendation, ask the user whether they want the analysis saved to a file.

Default save path:

- `product_reviews/product_review_<date>.md`

Where `<date>` should use a clear local date stamp such as `2026-04-01`.

Rules:

- Ask the user whether they want it saved somewhere else before writing
- If the user gives a custom path, use that path instead
- If the user wants it saved but does not care about the location, use the default path
- When saving, keep the output structured and readable in Markdown
- If the target path is outside the writable workspace, request permission before writing

If the user wants the project state updated, prefer these repo-local paths:

- catalog: `project-data/products/catalog.yml`
- selected product note: `project-data/products/<product-id>.md`
- current product pointer: `project-data/products/current-product.md`

## Output Format

Use this structure unless the user asks for something else:

### Intake Summary

Summarize the user's constraints and your working assumptions in 4-8 bullets.

### Candidate Shortlist

List the final 3-5 candidates with a one-line rationale each.

In refinement mode, rename this section to `Framing Shortlist` and list the strongest angle hypotheses.

### Research Findings

For each shortlisted idea, summarize the evidence from the research tools used.

### Scorecard

Present a compact score table or bullet-based comparison using the scorecard reference.

### Recommendation

Name one primary product idea and two backups.

In refinement mode, name the best framing to test next and whether the product should advance, stay in research, or be rejected for now.

### Next Validation Step

Recommend the next concrete action. Prefer one of:

- supplier scan
- landing page angle test
- ad creative test
- unit economics model
- competitor teardown

In refinement mode, prefer actions such as:

- competitor teardown for the best framing
- support / return-risk review
- messaging test
- unit economics sanity check

## Save Format

If the user wants the analysis written to a file, default to this structure unless they ask for another format:

### Scorecard

Start with the scorecard first.

### Recommendation

State the winner, backups, and the main reason the winner fits.

### Intake Summary

Summarize the constraints and working assumptions.

### Search Frame

State the included and excluded product types plus the expected traffic model.

### Research Findings

Summarize the evidence for each shortlisted idea.

### Detailed Score Reasoning

Explain the category-by-category score for each shortlisted idea.

### Market / Operations Notes

Capture relevant tax, shipping, market, or compliance notes with clear caveats.

### Next Validation Step

Name the next recommended validation action and what it should prove.

## Operating Rules

- Treat `project-data/products/catalog.yml` as the default local source of truth when present.
- When reviewing an existing catalog product, prefer refinement over re-ideation.
- Keep the interview short and adaptive.
- Prefer current evidence over intuition.
- Separate signals from conclusions.
- Avoid fragile "winner" calls when the data is mixed.
- Do not recommend products with obvious legal, medical, or safety risk without clearly flagging the risk.
- Optimize for viable first-store products, not abstract niche brainstorming.
- Do not write files silently. Confirm whether the user wants a custom save location before using the default path.
