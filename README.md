# Zernio extension for Gemini CLI

Schedule, publish and analyze social media across 18 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack and more) from Gemini CLI, plus a unified inbox, ads on 9 ad networks, conversion tracking and analytics. Powered by Zernio's hosted MCP server on API v2.

## Install

```
gemini extensions install https://github.com/zernio-dev/gemini-cli-extension
```

Start `gemini`. On first use of a Zernio tool, Gemini CLI opens your browser to sign in to Zernio and approve access. There is no API key to copy. You can also trigger sign-in with `/mcp auth zernio`.

No Zernio account yet? Create one during sign-in at https://zernio.com.

## What you can do

- "List my connected social accounts"
- "Schedule a LinkedIn post for tomorrow at 9am: ..."
- "Cross-post this to X, LinkedIn and Bluesky now"
- "Show my unread Instagram DMs"
- "What's the best time to post this week?"
- "List my active Meta ad campaigns and their spend"

## How it works

The extension bundles one remote MCP server, `https://mcp.zernio.com/v2/mcp` (streamable HTTP, Zernio API v2), authenticated with OAuth 2.0 (PKCE, dynamic client registration). Nothing runs locally. The tool list comes from the server, and every other API v2 operation is reachable through `search_operations` and `call_operation`, so new Zernio endpoints appear without updating the extension. `https://mcp.zernio.com/mcp` still serves v1 and becomes v2 on March 7, 2027. `GEMINI.md` adds short usage guidance for the model.

Network endpoints: `mcp.zernio.com` (MCP and OAuth) and `zernio.com` (sign-in). Credentials: an OAuth token stored by Gemini CLI. Revoke it any time from https://zernio.com/dashboard.

### API key instead of OAuth

For headless use, add the server with an API key in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "zernio": {
      "type": "http",
      "url": "https://mcp.zernio.com/v2/mcp",
      "headers": { "Authorization": "Bearer sk_your_key" }
    }
  }
}
```

Create a key at https://zernio.com/dashboard/api-keys.

## Links

- Website: https://zernio.com
- Docs: https://docs.zernio.com/resources/mcp
- Support: support@zernio.com

## License

MIT
