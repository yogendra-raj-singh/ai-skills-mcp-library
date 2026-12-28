---
type: mcp
category: Cloud & DevOps
name: netdata/netdata#Netdata
repo: netdata/netdata
official: true
source: https://github.com/netdata/netdata/blob/master/src/web/mcp/README.md
tags: [mcp, cloud-devops]
---

# netdata/netdata#Netdata

> [!info] Small context
> Discovery, exploration, reporting and root cause analysis over Netdata metrics, logs, systems, containers, processes and network connections.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [netdata/netdata#Netdata](https://github.com/netdata/netdata/blob/master/src/web/mcp/README.md)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Discovery, exploration, reporting and root cause analysis over Netdata metrics, logs, systems, containers, processes and network connections.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "netdata - netdatanetdata": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
