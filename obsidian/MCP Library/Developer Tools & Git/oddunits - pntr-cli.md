---
type: mcp
category: Developer Tools & Git
name: oddunits/pntr-cli
repo: oddunits/pntr-cli
official: true
source: https://github.com/oddunits/pntr-cli
tags: [mcp, developer-tools-git]
---

# oddunits/pntr-cli

> [!info] Small context
> Register PNTR dev subdomains, manage DNS records, receive email in a disposable inbox and capture inbound HTTP requests for webhook debugging.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [oddunits/pntr-cli](https://github.com/oddunits/pntr-cli)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Register PNTR dev subdomains, manage DNS records, receive email in a disposable inbox and capture inbound HTTP requests for webhook debugging.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "oddunits - pntr-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
