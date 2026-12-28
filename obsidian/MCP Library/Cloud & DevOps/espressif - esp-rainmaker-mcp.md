---
type: mcp
category: Cloud & DevOps
name: espressif/esp-rainmaker-mcp
repo: espressif/esp-rainmaker-mcp
official: true
source: https://github.com/espressif/esp-rainmaker-mcp
tags: [mcp, cloud-devops]
---

# espressif/esp-rainmaker-mcp

> [!info] Small context
> Manage and control ESP RainMaker devices.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [espressif/esp-rainmaker-mcp](https://github.com/espressif/esp-rainmaker-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage and control ESP RainMaker devices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "espressif - esp-rainmaker-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
