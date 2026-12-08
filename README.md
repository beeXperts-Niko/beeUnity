# beeUnity

Connect [beeUnity](https://beeunity.cloud) to **Grok Bot**, **Cursor**, and **ChatGPT** via a remote MCP server (Streamable HTTP) with OAuth 2.1 + PKCE.

Publisher: **beeUnity UG** · Support: [hi@beeunity.cloud](mailto:hi@beeunity.cloud)

## Channels

| Connector | MCP URL | Notes |
|---|---|---|
| **beeUnity** (default) | `https://app.beeunity.cloud/api/mcp/rest` | **Live** — product default |
| beeUnity Beta | `https://beta.beeunity.cloud/api/mcp/rest` | Needs Beta channel access |
| beeUnity Dev | `https://dev.beeunity.cloud/api/mcp/rest` | Needs Dev channel access |

## Packages in this repo

| Host | Path | Format |
|---|---|---|
| Grok Bot / Cursor | root (`mcp.json`, `.cursor-plugin/`) | Cursor Marketplace plugin |
| ChatGPT / Codex | `openai/` | OpenAI Agent Plugins 1.0.0 ZIP source |

Build ChatGPT ZIP from `openai/`:

```bash
cd openai && zip -r ../beeunity-chatgpt-plugin.zip . -x '*.DS_Store'
```

Upload at https://platform.openai.com/plugins

## Install

1. Install from the marketplace / plugin directory (once listed), **or** add the Live MCP URL.
2. Complete browser OAuth and choose a REST API key (**Settings → API keys**).
3. Confirm the connector shows **Connected**, then try a read before any write.

## Example prompts

**Read — stock**
> Show a few stock locations with quantities via beeUnity MCP.

**Write — stock adjustment (confirm first)**
> Book +1 of SKU bxp9501 onto A Zone 2 as a test, then reverse with −1.

## Auth & security

- OAuth Authorization Code + PKCE (no client secret in this repo).
- Tokens stay with the connector; never paste API keys into chat.
- Scopes follow the selected beeUnity REST API key.

## Privacy / Terms

- Website: https://beeunity.cloud
- Privacy: https://beeunity.cloud/datenschutz.php
- Terms: https://beeunity.cloud/agb.php

## License

MIT
