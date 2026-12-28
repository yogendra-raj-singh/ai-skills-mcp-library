---
type: mcp
category: Developer Tools & Git
name: skyhook-io/radar
repo: skyhook-io/radar
official: true
source: https://github.com/skyhook-io/radar
tags: [mcp, developer-tools-git]
---

# skyhook-io/radar

> [!info] Small context
> Query Kubernetes cluster topology, resources, events, logs and Helm/GitOps state across clusters via Radar, a Kubernetes visibility tool.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [skyhook-io/radar](https://github.com/skyhook-io/radar)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Query Kubernetes cluster topology, resources, events, logs and Helm/GitOps state across clusters via Radar, a Kubernetes visibility tool.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "skyhook-io - radar": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
