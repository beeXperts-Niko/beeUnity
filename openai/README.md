# beeUnity — ChatGPT Plugin (OpenAI Agent Plugins)

Remote MCP connector for ChatGPT / Codex Plugin Directory.

- MCP: `https://app.beeunity.cloud/api/mcp/rest`
- Auth: OAuth 2.1 + PKCE, Dynamic Client Registration
- Package format: Agent Plugins 1.0.0 (`plugin.json` + `mcp.json`)

Publisher: beeUnity UG · Support: hi@beeunity.cloud

## Build ZIP

From this `package/` folder:

```bash
zip -r ../beeunity-chatgpt-plugin-0.1.0.zip . -x '*.DS_Store'
```

Upload at https://platform.openai.com/plugins
