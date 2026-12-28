---
type: mcp
category: Communication & Translation
name: LLM-Pulse/llmpulse-mcp
repo: LLM-Pulse/llmpulse-mcp
official: true
source: https://github.com/LLM-Pulse/llmpulse-mcp
tags: [mcp, communication-translation]
---

# LLM-Pulse/llmpulse-mcp

> [!info] Small context
> LLM Pulse AI visibility analytics: brand mentions, citations, sentiment, share of voice, recommendations, GEO Writer, Search Console and AI traffic.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [LLM-Pulse/llmpulse-mcp](https://github.com/LLM-Pulse/llmpulse-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Marketing

## What it does
LLM Pulse AI visibility analytics: brand mentions, citations, sentiment, share of voice, recommendations, GEO Writer, Search Console and AI traffic.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "llm-pulse - llmpulse-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
