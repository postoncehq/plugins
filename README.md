<p align="center"><img src=".github/cover.png" alt="PostOnce plugins for Claude Code" width="100%"></p>

# PostOnce plugins for Claude Code

The Claude Code plugin marketplace for [PostOnce](https://postonce.to?utm_source=github&utm_campaign=plugins)'s social media MCP servers. Each plugin connects your agent to one platform through its official API and adds the writing skills for that platform.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=plugins)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=plugins) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=plugins) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=plugins) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=plugins) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=plugins) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=plugins) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=plugins) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=plugins) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=plugins) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=plugins) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=plugins)

```bash
claude plugin marketplace add postoncehq/plugins
claude plugin install postonce@postoncehq
```

The first time you use a PostOnce tool, Claude Code asks you to sign in to PostOnce (or run `/mcp` and pick postonce). No API key needed.

| Plugin | What it adds |
| --- | --- |
| [`postonce`](https://github.com/postoncehq/postonce-skills) | Crosspost to all 9 platforms: post-everywhere, content calendar, hook vault and viral formats, plus the publishing workflow |
| [`linkedin-mcp`](https://github.com/postoncehq/linkedin-mcp) | LinkedIn posts, carousels, formatting, headlines and profile copy |
| [`instagram-mcp`](https://github.com/postoncehq/instagram-mcp) | Instagram captions, carousels, Reel scripts, bios and hashtags |
| [`tiktok-mcp`](https://github.com/postoncehq/tiktok-mcp) | TikTok scripts, hooks, captions and photo slideshows |
| [`youtube-mcp`](https://github.com/postoncehq/youtube-mcp) | YouTube titles, descriptions, tags, scripts, Shorts and thumbnails |
| [`facebook-mcp`](https://github.com/postoncehq/facebook-mcp) | Facebook Page posts, Reels and page copy |
| [`x-mcp`](https://github.com/postoncehq/x-mcp) | X (Twitter) posts, threads, formatting and bios |
| [`threads-mcp`](https://github.com/postoncehq/threads-mcp) | Threads posts, crossposts and bios |
| [`bluesky-mcp`](https://github.com/postoncehq/bluesky-mcp) | Bluesky posts, bios and custom domain handles |
| [`pinterest-mcp`](https://github.com/postoncehq/pinterest-mcp) | Pinterest pins, descriptions, keywords, boards and blog-to-pins |

Every plugin also includes a content calendar skill and the shared `postonce` publishing skill. Claude (claude.ai and desktop) and ChatGPT users don't need a plugin: add `https://postonce.to/mcp` as a custom connector instead. See [PostOnce integrations](https://postonce.to/integrations?utm_source=github&utm_campaign=plugins).

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## License

MIT. See [LICENSE](LICENSE).
