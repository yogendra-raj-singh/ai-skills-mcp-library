---
type: mcp
category: Local System & Desktop
name: Easton-OU/rootpilot-mcp
repo: Easton-OU/rootpilot-mcp
official: false
source: https://github.com/Easton-OU/rootpilot-mcp
tags: [mcp, local-system-desktop]
---

# Easton-OU/rootpilot-mcp

> [!info] Small context
> Read-only SSH diagnostics for Linux and Docker servers using a fixed command allowlist, with secret redaction and per-command timeouts.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [Easton-OU/rootpilot-mcp](https://github.com/Easton-OU/rootpilot-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Read-only SSH diagnostics for Linux and Docker servers using a fixed command allowlist, with secret redaction and per-command timeouts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "easton-ou - rootpilot-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
