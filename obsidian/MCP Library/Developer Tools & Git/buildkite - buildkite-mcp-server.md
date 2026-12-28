---
type: mcp
category: Developer Tools & Git
name: buildkite/buildkite-mcp-server
repo: buildkite/buildkite-mcp-server
official: true
source: https://github.com/buildkite/buildkite-mcp-server
tags: [mcp, developer-tools-git]
---

# buildkite/buildkite-mcp-server

> [!info] Small context
> Buildkite: create pipelines, diagnose and fix failures, trigger builds, monitor job queues and more.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [buildkite/buildkite-mcp-server](https://github.com/buildkite/buildkite-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Buildkite: create pipelines, diagnose and fix failures, trigger builds, monitor job queues and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "buildkite - buildkite-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
