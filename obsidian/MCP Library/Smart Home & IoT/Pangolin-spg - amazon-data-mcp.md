---
type: mcp
category: Smart Home & IoT
name: Pangolin-spg/amazon-data-mcp
repo: Pangolin-spg/amazon-data-mcp
official: false
source: https://github.com/Pangolin-spg/amazon-data-mcp
tags: [mcp, smart-home-iot]
---

# Pangolin-spg/amazon-data-mcp

> [!info] Small context
> Read-only Amazon research via Pangolinfo: product details, keyword results, reviews, niche signals, Alexa shopping recommendations and AI-search data.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [Pangolin-spg/amazon-data-mcp](https://github.com/Pangolin-spg/amazon-data-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Read-only Amazon research via Pangolinfo: product details, keyword results, reviews, niche signals, Alexa shopping recommendations and AI-search data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pangolin-spg - amazon-data-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
