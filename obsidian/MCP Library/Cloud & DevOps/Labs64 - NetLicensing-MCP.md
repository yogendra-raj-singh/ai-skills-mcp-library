---
type: mcp
category: Cloud & DevOps
name: Labs64/NetLicensing-MCP
repo: Labs64/NetLicensing-MCP
official: true
source: https://github.com/Labs64/NetLicensing-MCP
tags: [mcp, cloud-devops]
---

# Labs64/NetLicensing-MCP

> [!info] Small context
> Manage the software licensing lifecycle in Labs64 NetLicensing through natural language.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [Labs64/NetLicensing-MCP](https://github.com/Labs64/NetLicensing-MCP)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage the software licensing lifecycle in Labs64 NetLicensing through natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "labs64 - netlicensing-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
