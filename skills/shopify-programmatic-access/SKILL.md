---
name: shopify-programmatic-access
description: Set up and verify programmatic access for Shopify store management. Use when Codex needs to help install browser MCP tooling, create or install a Shopify custom app, configure Admin API scopes, exchange client credentials for a short-lived Admin API token, verify the real myshopify domain, and test GraphQL access before automating store operations.
---

# Shopify Programmatic Access

## Overview

Use this skill to establish the control plane for Shopify store management. The goal is to get from "I have a store" to "Codex can safely inspect and operate the store through browser automation and the Shopify Admin GraphQL API."

## Workflow

### 1. Clarify the access path

Figure out which control surfaces are needed:

- browser automation through MCP
- Shopify Admin GraphQL API
- both

Prefer:

- MCP for browser-driven flows and admin inspection
- Admin API for repeatable store operations

### 2. Set up browser MCP

If browser control is needed, make sure Codex has a working browser MCP entry.

Current local convention:

- MCP server name: `firefox-playwright`
- command: `npx @playwright/mcp@latest --browser=firefox`

If the MCP browser is registered but Firefox is missing, install it with:

- `npx @playwright/mcp install-browser firefox`

### 3. Set up the Shopify custom app

Use a store-owned custom app, not a public app.

Confirm:

- the app exists
- the app is installed on the target store
- Admin API scopes are enabled before install

Typical scope categories to review:

- products
- inventory
- locations
- orders
- fulfillments
- delivery / shipping settings

### 4. Gather credentials safely

Use:

- client ID
- client secret
- real `.myshopify.com` domain

Do not confuse:

- `admin.shopify.com/store/...` admin URLs
- guessed store slugs
- the real `myshopifyDomain` returned by the API

Treat secrets as sensitive. If a secret is exposed in chat or logs, rotate it.

### 5. Exchange for a short-lived token

Use the client credentials flow against:

- `https://{shop}.myshopify.com/admin/oauth/access_token`

Expected response:

- `access_token`
- `expires_in`
- sometimes `scope`

If the request fails with `app_not_installed`, install the custom app on the store and retry.

### 6. Verify access with GraphQL

Run a safe read-only query first.

Preferred verification query:

```graphql
query {
  shop {
    name
    myshopifyDomain
  }
}
```

Use the result to confirm the real store domain before building more automation.

### 7. Hand off to operations

Once the token and store identity are verified, use the Admin API for:

- shipping setup
- product management
- inventory
- order reads
- fulfillment flows

Do not make destructive changes until a read-only verification succeeds.

## Troubleshooting

### `app_not_installed`

If the token exchange fails with `app_not_installed`:

- the custom app exists, but is not installed on the store
- install the app on the target store, then retry the token exchange

### Token works but queries return `ACCESS_DENIED`

If token exchange succeeds but read queries fail:

- check `currentAppInstallation.accessScopes`
- if the list is empty or missing required scopes, the app is under-scoped
- enable the missing Admin API scopes
- save and reinstall or update the app installation
- then retry with a fresh token if needed

### Admin URL slug does not match the real store domain

Do not trust:

- `admin.shopify.com/store/...` URLs
- guessed store names

Always verify the real store identity with:

```graphql
query {
  shop {
    name
    myshopifyDomain
  }
}
```

### Intermittent DNS or sandbox network failures

If a previously working domain suddenly fails to resolve:

- distinguish network failure from Shopify auth failure
- retry the request first
- if the environment is sandboxed and DNS is flaky, use escalated network access when appropriate
- do not assume the token or store domain is wrong just because one request hits a transient network error

### Secret exposure

If a client secret or other sensitive credential is pasted into chat or logs:

- treat it as compromised
- rotate it after finishing the immediate setup or sooner if possible
- use short-lived access tokens for operations rather than reusing the secret directly

## Output Format

Use this structure unless the user asks for something else:

### Access Summary

State the working MCP/browser setup and Shopify API status.

### Credentials Status

State what exists, what is verified, and what must be rotated.

### Verified Store Identity

State the real `myshopifyDomain`.

### Next Operational Step

Recommend the next safe API task, usually:

- shipping inspection
- product creation
- inventory setup

## Operating Rules

- Prefer the real `myshopifyDomain` returned by the API over guessed store names.
- Treat any exposed secret as compromised and rotate it.
- Start with read-only verification before operational mutations.
- Use browser MCP for admin/UI help and Admin GraphQL API for repeatable execution.
