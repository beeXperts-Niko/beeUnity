# beeUnity MCP Plugin

Connect [beeUnity](https://beeunity.cloud) to Grok Bot and Cursor via a remote MCP server (Streamable HTTP) with OAuth 2.1 + PKCE.

## What it does

After you add the plugin and sign in, the bot can use your beeUnity REST API scopes for fulfillment and commerce — stock, locations, orders, shipping, sync, and more.

## Install

1. Install from the Grok Bot / Cursor Marketplace (once listed), **or** add the MCP URL manually:
   - MCP URL: `https://dev.beeunity.cloud/api/mcp/rest`
2. Complete the browser OAuth consent and pick a REST API key under **Settings → API keys**.
3. Try a read prompt, then a write prompt (always confirm writes).

## Example prompts

**Read — stock**
> How much FLUX-001 is on location A1-01?

**Write — inbound (confirm first)**
> Book 20 units of FLUX-001 onto A1-01.

**Read — orders**
> Show my latest open orders.

**Write — sync (confirm first)**
> Start an order sync for my shop connection.

## Auth

- OAuth Authorization Code + PKCE (no client secret in this repo).
- Tokens stay on the connector backend; they are never pasted into chat.
- Support: `hi@beeunity.cloud`

## Privacy / Terms

- Website: https://beeunity.cloud
- Privacy: https://beeunity.cloud/datenschutz.php
- Terms: https://beeunity.cloud/agb.php

## License

MIT
