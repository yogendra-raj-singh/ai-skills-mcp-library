---
type: mcp
category: Education & Reference
name: jshelley/briefing-mcp
repo: jshelley/briefing-mcp
official: false
source: https://github.com/jshelley/briefing-mcp
tags: [mcp, education-reference]
---

# jshelley/briefing-mcp

> [!info] Small context
> Hourly LLM-ranked news briefings (AI, markets, sports, world) as structured JSON and e-ink pages, plus provenance data for every candidate story.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [jshelley/briefing-mcp](https://github.com/jshelley/briefing-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Hourly LLM-ranked news briefings (AI, markets, sports, world) as structured JSON and e-ink pages, plus provenance data for every candidate story.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jshelley - briefing-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
