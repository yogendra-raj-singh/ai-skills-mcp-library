---
type: mcp
category: Productivity & Office
name: Bidsketch/signwell-mcp
repo: Bidsketch/signwell-mcp
official: true
source: https://github.com/Bidsketch/signwell-mcp
tags: [mcp, productivity-office]
---

# Bidsketch/signwell-mcp

> [!info] Small context
> SignWell e-signatures: create documents from files or templates, send for signing, track status, send reminders, download signed PDFs and manage templates.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [Bidsketch/signwell-mcp](https://github.com/Bidsketch/signwell-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
SignWell e-signatures: create documents from files or templates, send for signing, track status, send reminders, download signed PDFs and manage templates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bidsketch - signwell-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
