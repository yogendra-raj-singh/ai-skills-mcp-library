---
type: mcp
category: Cloud & DevOps
name: pydantic/logfire-mcp
repo: pydantic/logfire-mcp
official: true
source: https://github.com/pydantic/logfire-mcp
tags: [mcp, cloud-devops]
---

# pydantic/logfire-mcp

> [!info] Small context
> Access OpenTelemetry traces and metrics through Logfire.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [pydantic/logfire-mcp](https://github.com/pydantic/logfire-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Access OpenTelemetry traces and metrics through Logfire.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pydantic - logfire-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
