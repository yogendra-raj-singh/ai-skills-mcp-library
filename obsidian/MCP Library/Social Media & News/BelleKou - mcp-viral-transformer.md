---
type: mcp
category: Social Media & News
name: BelleKou/mcp-viral-transformer
repo: BelleKou/mcp-viral-transformer
official: false
source: https://github.com/BelleKou/mcp-viral-transformer
tags: [mcp, social-media-news]
---

# BelleKou/mcp-viral-transformer

> [!info] Small context
> Turn URLs into viral posts with a remake command.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [BelleKou/mcp-viral-transformer](https://github.com/BelleKou/mcp-viral-transformer)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Turn URLs into viral posts with a remake command.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bellekou - mcp-viral-transformer": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
