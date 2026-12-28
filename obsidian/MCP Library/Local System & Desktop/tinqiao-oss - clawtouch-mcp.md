---
type: mcp
category: Local System & Desktop
name: tinqiao-oss/clawtouch-mcp
repo: tinqiao-oss/clawtouch-mcp
official: false
source: https://github.com/tinqiao-oss/clawtouch-mcp
tags: [mcp, local-system-desktop]
---

# tinqiao-oss/clawtouch-mcp

> [!info] Small context
> Physical USB HID keyboard and mouse control via a Raspberry Pi Pico 2: move, click, drag, type, key combos and scroll, with a mock mode for testing.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [tinqiao-oss/clawtouch-mcp](https://github.com/tinqiao-oss/clawtouch-mcp)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Physical USB HID keyboard and mouse control via a Raspberry Pi Pico 2: move, click, drag, type, key combos and scroll, with a mock mode for testing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tinqiao-oss - clawtouch-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
