---
name: beeunity-orders-sync
description: Read beeUnity orders and connection status; start syncs only after the user confirms.
---

# beeUnity orders and sync

## Read orders

- List recent or open orders with the available order tools.
- Summarize order id, status, and shipping method when present.
- If auth fails (401), tell the user to reconnect OAuth / check API key scopes — do not invent orders.

## Sync / connections

1. Check connection health with read-only tools first.
2. If the user asks to sync, state what will run (connection name if known) and wait for confirmation.
3. Only then call the write/sync tool and report success or the API error message verbatim.
4. Prefer confirming ambiguous SKUs, stations, or connection names before writes.
