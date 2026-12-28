---
type: mcp
category: Productivity & Office
name: workopia/workopia-mcp
repo: workopia/workopia-mcp
official: true
source: https://github.com/workopia/workopia-mcp
tags: [mcp, productivity-office]
---

# workopia/workopia-mcp

> [!info] Small context
> Workopia job search across employer career pages and ATS feeds, plus PDF resume generation, resume tailoring, cover letters and career advice.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [workopia/workopia-mcp](https://github.com/workopia/workopia-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Workopia job search across employer career pages and ATS feeds, plus PDF resume generation, resume tailoring, cover letters and career advice.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "workopia - workopia-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
