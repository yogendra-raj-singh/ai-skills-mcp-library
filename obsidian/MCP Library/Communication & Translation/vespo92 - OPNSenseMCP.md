---
type: mcp
category: Communication & Translation
name: vespo92/OPNSenseMCP
repo: vespo92/OPNSenseMCP
official: false
source: https://github.com/vespo92/OPNSenseMCP
tags: [mcp, communication-translation]
---

# vespo92/OPNSenseMCP

> [!info] Small context
> Manage and interact with the OPNsense open source firewall in natural language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [vespo92/OPNSenseMCP](https://github.com/vespo92/OPNSenseMCP)
- **Official / reference server:** —
- **Listed under:** Security

## What it does
Manage and interact with the OPNsense open source firewall in natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vespo92 - opnsensemcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
