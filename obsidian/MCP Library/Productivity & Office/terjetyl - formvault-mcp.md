---
type: mcp
category: Productivity & Office
name: terjetyl/formvault-mcp
repo: terjetyl/formvault-mcp
official: true
source: https://github.com/terjetyl/formvault-mcp
tags: [mcp, productivity-office]
---

# terjetyl/formvault-mcp

> [!info] Small context
> Create and manage GDPR-compliant, EU-hosted forms from your AI assistant. List, create and delete forms and read submissions, with API keys scoped to one organisation.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [terjetyl/formvault-mcp](https://github.com/terjetyl/formvault-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Create and manage GDPR-compliant, EU-hosted forms from your AI assistant. List, create and delete forms and read submissions, with API keys scoped to one organisation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "terjetyl - formvault-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
