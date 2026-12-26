# Zernio extension for Gemini CLI

Schedule, publish and analyze social media across 18 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack and more) from Gemini CLI, plus a unified inbox, paid ads, conversion tracking, analytics and white-label creator campaigns. Powered by our hosted MCP server.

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
- "Create a $1 CPM creator campaign for TikTok and Reels under this user's profile and review pending clips"

## How it works

The extension bundles one remote MCP server, `https://mcp.zernio.com/mcp` (streamable HTTP), authenticated with OAuth 2.0 (PKCE, dynamic client registration). Nothing runs locally. The tool list comes from the server, so new Zernio endpoints appear without updating the extension. `GEMINI.md` adds short usage guidance for the model.

Network endpoints: `mcp.zernio.com` (MCP and OAuth) and `zernio.com` (sign-in). Credentials: an OAuth token stored by Gemini CLI. Revoke it any time from https://zernio.com/dashboard.

### API key instead of OAuth

For headless use with API v2, configure a separate server in `~/.gemini/settings.json`. The bundled OAuth server still uses API v1. On the v2 server, use `search_operations` and `call_operation` to discover and run operations.

```json
{
  "mcpServers": {
    "zernio-v2": {
      "httpUrl": "https://mcp.zernio.com/v2/mcp",
      "headers": { "Authorization": "Bearer $ZERNIO_API_KEY" }
    }
  }
}
```

Set `ZERNIO_API_KEY` in your environment using a key from https://zernio.com/dashboard/api-keys.

## Links

- Website: https://zernio.com
- Docs: https://docs.zernio.com/resources/mcp
- Support: support@zernio.com

## License

MIT
