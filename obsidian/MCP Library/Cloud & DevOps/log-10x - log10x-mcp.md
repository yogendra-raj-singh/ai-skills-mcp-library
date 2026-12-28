---
type: mcp
category: Cloud & DevOps
name: log-10x/log10x-mcp
repo: log-10x/log10x-mcp
official: true
source: https://github.com/log-10x/log10x-mcp
tags: [mcp, cloud-devops]
---

# log-10x/log10x-mcp

> [!info] Small context
> Rank log patterns by volume and cost, then compact (Splunk, self-managed Elasticsearch), tier down or offload the excess over each cap. Runs locally; no log data reaches log10x.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [log-10x/log10x-mcp](https://github.com/log-10x/log10x-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Rank log patterns by volume and cost, then compact (Splunk, self-managed Elasticsearch), tier down or offload the excess over each cap. Runs locally; no log data reaches log10x.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "log-10x - log10x-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
