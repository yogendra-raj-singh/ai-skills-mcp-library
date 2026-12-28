---
type: mcp
category: Communication & Translation
name: axliupore/mcp-code-runner
repo: axliupore/mcp-code-runner
official: false
source: https://github.com/axliupore/mcp-code-runner
tags: [mcp, communication-translation]
---

# axliupore/mcp-code-runner

> [!info] Small context
> Run code in multiple programming languages locally via Docker.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [axliupore/mcp-code-runner](https://github.com/axliupore/mcp-code-runner)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Run code in multiple programming languages locally via Docker.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "axliupore - mcp-code-runner": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
