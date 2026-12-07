---
name: beeunity-fulfillment
description: Look up beeUnity stock and locations, then book inbound movements only after explicit user confirmation.
---

# beeUnity fulfillment

Use the beeUnity MCP tools that match the user's installed modules and API key scopes.

## Read stock

1. Resolve product and location codes with lookup helpers when available.
2. Call stock/location list or get tools.
3. Answer with quantity, SKU, and location code. Do not invent IDs.

## Write inbound

1. Propose the movement (type inbound, SKU, quantity, target location).
2. Wait for an explicit yes from the user.
3. Call the movement create tool.
4. Verify with a movements list or stock read and cite the result.

Never call destructive or activate tools unless the user clearly asked and confirmed.
