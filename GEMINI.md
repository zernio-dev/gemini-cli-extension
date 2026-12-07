# Zernio

The `zernio` MCP server gives you access to the Zernio API (https://zernio.com): social media posting, a unified inbox, ads, conversion tracking and analytics across 18 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack and more).

## Using the tools

- The server runs Zernio API v2. The most used operations are tools of their own (`list_accounts`, `list_posts`, `create_post`, `list_conversations`, `send_message`, `get_post_metrics`...). For anything else, call `search_operations` with what you want to do (for example "list ad campaigns"), then `call_operation` with the exact `operation_id` it returns and `arguments` (path and query parameters by name, the JSON body as `body`). Do not guess operation names.
- For questions about the Zernio API itself, read https://docs.zernio.com.
- Before posting, call `list_accounts` to find the right connected account, and send each destination as `{ "platform": ..., "accountId": ... }` in the `platforms` of `create_post`. When a user has more than one account on the same platform, ask which one; never guess.
- Confirm with the user before publishing, deleting posts, sending messages or changing ad spend.
- Times are ISO 8601. Ask for the user's timezone when scheduling if it is not clear.

## Authentication

The server uses OAuth. On first use, Gemini CLI opens a browser to sign in to Zernio. If authentication fails, run `/mcp auth zernio`.

Docs: https://docs.zernio.com/resources/mcp
