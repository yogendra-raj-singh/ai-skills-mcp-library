---
type: mcp
category: Media & Entertainment
name: spicyapi-ai/spicy-mcp
repo: spicyapi-ai/spicy-mcp
official: true
source: https://github.com/spicyapi-ai/spicy-mcp
tags: [mcp, media-entertainment]
---

# spicyapi-ai/spicy-mcp

> [!info] Small context
> Official SpicyAPI server: browse 200+ image, video, audio and chat models (Seedance, Kling, Wan, MiniMax, Suno), get exact USD quotes, upload local files, create generation tasks and collect results, with a confirmation before every paid step.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [spicyapi-ai/spicy-mcp](https://github.com/spicyapi-ai/spicy-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Official SpicyAPI server: browse 200+ image, video, audio and chat models (Seedance, Kling, Wan, MiniMax, Suno), get exact USD quotes, upload local files, create generation tasks and collect results, with a confirmation before every paid step.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "spicyapi-ai - spicy-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
