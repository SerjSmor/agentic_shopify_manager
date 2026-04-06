---
name: brand-definition
description: Define and refine a consumer brand for a Shopify store. Use when Codex needs to interview the user about audience, taste, emotional promise, naming preferences, and brand boundaries; generate naming territory and store-name options; and run lightweight availability screening for obvious collisions before a user gets attached to a name.
---

# Brand Definition

## Overview

Use this skill to build a brand, not just to brainstorm names. Start by extracting audience, taste, emotional promise, and product boundaries. Then define the brand core, generate naming territory, shortlist names, and run a lightweight availability screen.

This skill is especially useful when the user has product ideas but the store still lacks a coherent identity.

## Workflow

### 1. Resolve project context

Look for local project state before asking broad questions.

Default product catalog path:

- `project-data/products/catalog.yml`

Useful local context:

- selected product
- backup products
- product notes
- competitor reviews
- prior naming discussions if they exist in project files

Use this context to understand what the brand must be able to hold together.

### 2. Run a short brand interview

Ask only the minimum needed to define the brand. Prefer 5-8 focused questions.

Cover:

- customer description
- priorities such as simple / beautiful / efficient / cheap
- what the brand should never feel like
- emotional promise
- primary product domain and expansion path
- how visible the geeky or technical layer should be
- tone preference
- naming preference: direct, abstract, descriptive, or subtle-reference

Do not ask all possible branding questions. Stop once the core tensions are clear.

### 3. Define the brand core

Synthesize the answers into:

- one-line customer description
- brand promise
- emotional outcome
- taste profile
- product filter
- anti-patterns

Be explicit about contradictions and tradeoffs.

Example:

- accessible premium, not bargain
- warm and human, but still minimal and design-led
- noticeably geeky in details, not in the main brand name

### 4. Define naming territory

Translate the brand core into naming lanes.

For each lane, explain:

- what it communicates
- what it risks
- whether it is on-brand

Common lane types:

- spatial and calm
- utility and method
- form and design
- subtle technical undertone
- lifestyle and environment

Do not jump straight to raw names without first defining the territory.

### 5. Generate names

Generate names in batches, usually 10-20 at a time, clustered by territory.

Prefer names that are:

- short
- pronounceable
- understandable
- aligned with the stated taste
- flexible enough for expansion

Avoid names that are:

- too generic to own
- too memey or jokey
- too technical for normal buyers
- too narrow for future expansion

### 6. Screen availability lightly

Use the guidance in [name-screening.md](./references/name-screening.md).

Run a lightweight market-collision screen before presenting finalists too confidently.

Check for:

- obvious existing stores or brands with the same or very similar name
- adjacent category overlap that would make the name messy to own
- existing phrases that are too generic or already culturally loaded

This is not a trademark opinion and not a legal clearance.

If current information is needed, browse the web and cite the sources used.

### 7. Rank finalists

Rank finalists against:

- brand fit
- clarity
- distinctiveness
- memorability
- expansion potential
- collision risk

If a nice name is already too occupied, say so clearly and move it down.

### 8. Recommend a direction

End with:

- best current name
- 2-4 backups
- why the winner fits
- why rejected names failed
- what should be validated next

If the naming is not ready, say that the brand needs another round instead of forcing a weak answer.

### 9. Offer to save the analysis

After presenting the recommendation, ask whether the user wants the analysis saved.

Default save path:

- `brand_reviews/brand-review-<date>.md`

Where `<date>` should use a clear local date stamp such as `2026-04-04`.

Rules:

- ask before writing
- use a custom path if the user gives one
- otherwise use the default path
- keep the saved analysis structured and readable

## Output Format

Use this structure unless the user asks for something else:

### Brand Core

Summarize audience, promise, tone, and boundaries.

### Naming Territory

Describe the strongest naming lanes and what each implies.

### Name Shortlist

Present the best candidates with one-line rationale each.

### Availability Screen

Summarize obvious collisions and which names are too occupied.

### Recommendation

Give one preferred name and a few backups.

## Operating Rules

- Build the brand before naming it.
- Prefer simple, direct language unless the user explicitly wants something more abstract.
- Use local project state to keep the brand connected to actual products.
- Treat availability checks as lightweight screening, not legal clearance.
- Clearly distinguish taste fit from name availability.
