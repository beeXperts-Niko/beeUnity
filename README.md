# beeUnity MCP Plugin

Connect [beeUnity](https://beeunity.cloud) to **Grok Bot** and **Cursor** via a remote MCP server (Streamable HTTP) with OAuth 2.1 + PKCE (CIMD / Dynamic Client Registration).

Publisher: **beeUnity UG** · Support: [hi@beeunity.cloud](mailto:hi@beeunity.cloud) · Work email: `account@beeunity.cloud`

## What it does

After you add the plugin and sign in, the assistant uses your beeUnity REST API key scopes for fulfillment and commerce — stock, locations, orders, shipping, sync, and related module tools. Access is limited to the key you pick on the consent screen.

## Install

1. Install from the Grok Bot / Cursor Marketplace (once listed), **or** add a custom MCP:
   - URL: `https://dev.beeunity.cloud/api/mcp/rest`
2. Complete the browser OAuth flow and choose a REST API key (**Settings → API keys** in beeUnity).
3. Confirm the connector shows **Connected**, then try a read prompt before any write.

## Example prompts

**Read — stock**
> Show a few stock locations with quantities via beeUnity MCP.

**Write — stock adjustment (confirm / Auto-Review first)**
> Book +1 of SKU bxp9501 onto A Zone 2 as a test, then reverse with −1.

**Read — orders**
> Show my latest open orders.

**Write — sync (confirm first)**
> Start an order sync for my shop connection.

Always confirm writes. Prefer Auto-Review or “ask first” for write tools.

## Auth & security

- OAuth Authorization Code + PKCE (no client secret in this repo).
- Tokens stay with the connector; never paste API keys or tokens into chat.
- Scopes follow the selected beeUnity REST API key.
- Report security issues to `hi@beeunity.cloud`.

## Privacy / Terms

- Website: https://beeunity.cloud
- Privacy: https://beeunity.cloud/datenschutz.php
- Terms: https://beeunity.cloud/agb.php

## Support

1. Check connector status in Grok Bot / Cursor (Connected, tool count).
2. Retry OAuth if tools fail with 401.
3. Contact support with your beeUnity service code (no passwords): `hi@beeunity.cloud`

## License

MIT
