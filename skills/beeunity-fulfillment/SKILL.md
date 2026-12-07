---
name: beeunity-fulfillment
description: Look up beeUnity stock and locations, then book inventory movements only after explicit user confirmation. Prefer the Live beeUnity connector unless the user asked for Beta or Dev.
---

# beeUnity fulfillment

Use the beeUnity MCP tools that match the user's installed modules and API key scopes.

## Channel

- Default connector: **beeUnity** (Live, `app.beeunity.cloud`).
- Use **beeUnity Beta** / **beeUnity Dev** only when the user explicitly wants that channel and those connectors are connected.

## Read stock

1. Resolve product and location codes with lookup helpers when available.
2. Call stock/location list or get tools.
3. Answer with quantity, SKU, and location code. Do not invent IDs.

## Write movements

1. Propose the movement (direction, SKU, quantity, location) in plain language.
2. Wait for an explicit yes / confirmation from the user (or Auto-Review approval).
3. Call the write tool once.
4. Verify with a stock read or movements result and cite IDs from the API response.
5. For QA or test bookings, offer an immediate reverse movement so net stock stays unchanged.

Never call destructive, delete, or activate tools unless the user clearly asked and confirmed.
