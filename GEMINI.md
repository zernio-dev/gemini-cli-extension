# Zernio

The `zernio` MCP server gives you access to the Zernio API (https://zernio.com): social media posting, a unified inbox, ads, conversion tracking and analytics across 18 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack and more).

## Using the tools

- Most tools are not listed up front. Call `search_tools` with what you want to do (for example "list inbox conversations"), then call `call_tool` with the exact name and arguments it returns. Do not guess tool names.
- Use `docs_search` for questions about the Zernio API itself.
- Before posting, call `accounts_list` to find the right connected account. When a user has more than one account on the same platform, pass `account_id` (or `account_ids` for cross-posting) explicitly. If a write tool returns a list of candidate accounts, pick the right one and retry; never guess.
- Confirm with the user before publishing, deleting posts, sending messages or changing ad spend.
- Times are ISO 8601. Ask for the user's timezone when scheduling if it is not clear.

## Authentication

The server uses OAuth. On first use, Gemini CLI opens a browser to sign in to Zernio. If authentication fails, run `/mcp auth zernio`.

Docs: https://docs.zernio.com/resources/mcp
