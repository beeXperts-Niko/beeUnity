# beeUnity

Connect [beeUnity](https://beeunity.cloud) to **Grok Bot** and **Cursor** via a remote MCP server (Streamable HTTP) with OAuth 2.1 + PKCE.

Publisher: **beeUnity UG** · Support: [hi@beeunity.cloud](mailto:hi@beeunity.cloud)

## Channels

| Connector | MCP URL | Who |
|---|---|---|
| **beeUnity** (default) | `https://app.beeunity.cloud/api/mcp/rest` | Everyone — **Live** |
| beeUnity Beta | `https://beta.beeunity.cloud/api/mcp/rest` | Users with Beta channel access |
| beeUnity Dev | `https://dev.beeunity.cloud/api/mcp/rest` | Users with Dev channel access |

Install the plugin, then connect **beeUnity** for Live. Enable Beta/Dev only if your beeUnity account may use those channels (same rights as the in-app channel switcher).

## Install

1. Install from the Grok Bot / Cursor Marketplace (once listed), **or** add the Live MCP URL above manually.
2. Complete browser OAuth and choose a REST API key (**Settings → API keys**).
3. Confirm the connector shows **Connected**, then try a read before any write.

## Example prompts

**Read — stock**
> Show a few stock locations with quantities via beeUnity MCP.

**Write — stock adjustment (confirm first)**
> Book +1 of SKU bxp9501 onto A Zone 2 as a test, then reverse with −1.

**Read — orders**
> Show my latest open orders.

## Auth & security

- OAuth Authorization Code + PKCE (no client secret in this repo).
- Tokens stay with the connector; never paste API keys into chat.
- Scopes follow the selected beeUnity REST API key.
- Report security issues to `hi@beeunity.cloud`.

## Privacy / Terms

- Website: https://beeunity.cloud
- Privacy: https://beeunity.cloud/datenschutz.php
- Terms: https://beeunity.cloud/agb.php

## License

MIT
