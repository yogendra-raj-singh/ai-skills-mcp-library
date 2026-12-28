---
type: mcp
category: Cloud & DevOps
name: fclairamb/solidping
repo: fclairamb/solidping
official: true
source: https://github.com/fclairamb/solidping
tags: [mcp, cloud-devops]
---

# fclairamb/solidping

> [!info] Small context
> Uptime monitoring over MCP. List and create checks, read incidents and results, manage maintenance windows and status pages. Self-hosted single Go binary, 40 check types, probes in several regions.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [fclairamb/solidping](https://github.com/fclairamb/solidping)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Uptime monitoring over MCP. List and create checks, read incidents and results, manage maintenance windows and status pages. Self-hosted single Go binary, 40 check types, probes in several regions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fclairamb - solidping": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
