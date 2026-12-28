---
type: mcp
category: Education & Reference
name: nangman-infra/touch-browser
repo: nangman-infra/touch-browser
official: false
source: https://github.com/nangman-infra/touch-browser
tags: [mcp, education-reference]
---

# nangman-infra/touch-browser

> [!info] Small context
> Evidence-grounded web research: verify claims on pages with citations, confidence bands and policy reports, and synthesize multi-page sessions.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [nangman-infra/touch-browser](https://github.com/nangman-infra/touch-browser)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Evidence-grounded web research: verify claims on pages with citations, confidence bands and policy reports, and synthesize multi-page sessions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nangman-infra - touch-browser": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
