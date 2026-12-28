---
type: mcp
category: Productivity & Office
name: JayOfemi/byakugan
repo: JayOfemi/byakugan
official: false
source: https://github.com/JayOfemi/byakugan
tags: [mcp, productivity-office]
---

# JayOfemi/byakugan

> [!info] Small context
> Local AI-text analysis: AI detection, exact AI-tell spans, a reuse check and a grammar pass.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [JayOfemi/byakugan](https://github.com/JayOfemi/byakugan)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Local AI-text analysis: AI detection, exact AI-tell spans, a reuse check and a grammar pass.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jayofemi - byakugan": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
