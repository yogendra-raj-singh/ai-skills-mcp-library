---
type: mcp
category: Local System & Desktop
name: blinkingbit-oss/execkit
repo: blinkingbit-oss/execkit
official: false
source: https://github.com/blinkingbit-oss/execkit
tags: [mcp, local-system-desktop]
---

# blinkingbit-oss/execkit

> [!info] Small context
> Stateful, auditable shell sessions over local, SSH and Docker, with secret redaction, output budgeting and a read-only live transcript viewer.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [blinkingbit-oss/execkit](https://github.com/blinkingbit-oss/execkit)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Stateful, auditable shell sessions over local, SSH and Docker, with secret redaction, output budgeting and a read-only live transcript viewer.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "blinkingbit-oss - execkit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
