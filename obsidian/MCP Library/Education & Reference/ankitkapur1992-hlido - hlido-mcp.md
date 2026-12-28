---
type: mcp
category: Education & Reference
name: ankitkapur1992-hlido/hlido-mcp
repo: ankitkapur1992-hlido/hlido-mcp
official: false
source: https://github.com/ankitkapur1992-hlido/hlido-mcp
tags: [mcp, education-reference]
---

# ankitkapur1992-hlido/hlido-mcp

> [!info] Small context
> Hlido trust scores, claim audits and comparisons for reviewed AI agents: tier verdicts, per-claim pass/fail audits and signed evidence.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [ankitkapur1992-hlido/hlido-mcp](https://github.com/ankitkapur1992-hlido/hlido-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Hlido trust scores, claim audits and comparisons for reviewed AI agents: tier verdicts, per-claim pass/fail audits and signed evidence.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ankitkapur1992-hlido - hlido-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
