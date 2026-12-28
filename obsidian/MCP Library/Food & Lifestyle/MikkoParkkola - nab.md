---
type: mcp
category: Food & Lifestyle
name: MikkoParkkola/nab
repo: MikkoParkkola/nab
official: false
source: https://github.com/MikkoParkkola/nab
tags: [mcp, food-lifestyle]
---

# MikkoParkkola/nab

> [!info] Small context
> Fetch any URL as clean Markdown, with HTTP/3, JS rendering, anti-fingerprinting, browser cookie auth and 1Password integration.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [MikkoParkkola/nab](https://github.com/MikkoParkkola/nab)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Fetch any URL as clean Markdown, with HTTP/3, JS rendering, anti-fingerprinting, browser cookie auth and 1Password integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mikkoparkkola - nab": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
