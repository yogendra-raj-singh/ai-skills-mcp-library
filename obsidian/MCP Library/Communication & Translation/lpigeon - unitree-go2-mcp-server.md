---
type: mcp
category: Communication & Translation
name: lpigeon/unitree-go2-mcp-server
repo: lpigeon/unitree-go2-mcp-server
official: false
source: https://github.com/lpigeon/unitree-go2-mcp-server
tags: [mcp, communication-translation]
---

# lpigeon/unitree-go2-mcp-server

> [!info] Small context
> Control the Unitree Go2 robot with natural language commands interpreted by an LLM.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [lpigeon/unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Control the Unitree Go2 robot with natural language commands interpreted by an LLM.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lpigeon - unitree-go2-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
