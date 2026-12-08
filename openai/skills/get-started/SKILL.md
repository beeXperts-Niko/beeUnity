---
name: get-started
description: Connect beeUnity in ChatGPT via OAuth and run a first stock read before any write.
---

# Get started with beeUnity

## Connect

1. Install or enable the **beeUnity** plugin.
2. Complete browser OAuth on `app.beeunity.cloud`.
3. On the consent screen choose a REST API key (Settings → API keys) and allow access.
4. Confirm the connector shows as connected.

## First prompts

**Read**
> Show a few stock locations with quantities via beeUnity.

**Write (confirm first)**
> Book +1 of SKU bxp9501 onto A Zone 2 as a QA test, then reverse with −1.

## Rules

- Prefer Live (`app.beeunity.cloud`).
- Never invent stock or order IDs.
- Wait for explicit confirmation before inventory writes, syncs, deletes, or activations.
- Support: hi@beeunity.cloud
