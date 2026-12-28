---
type: mcp
category: Smart Home & IoT
name: purinzan/gx3-cli-mcp
repo: purinzan/gx3-cli-mcp
official: false
source: https://github.com/purinzan/gx3-cli-mcp
tags: [mcp, smart-home-iot]
---

# purinzan/gx3-cli-mcp

> [!info] Small context
> Unofficial, read-only analysis of Mitsubishi MELSEC GX Works3 PLC projects: trace ladder logic, find device reads and writes and search device comments.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [purinzan/gx3-cli-mcp](https://github.com/purinzan/gx3-cli-mcp)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Unofficial, read-only analysis of Mitsubishi MELSEC GX Works3 PLC projects: trace ladder logic, find device reads and writes and search device comments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "purinzan - gx3-cli-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
