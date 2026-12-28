---
type: mcp
category: Local System & Desktop
name: tarides/sudo-proxy
repo: tarides/sudo-proxy
official: false
source: https://github.com/tarides/sudo-proxy
tags: [mcp, local-system-desktop]
---

# tarides/sudo-proxy

> [!info] Small context
> Run privileged commands locally or over SSH, each gated by a single-keypress human approval before sudo, with audit logging and no stored password.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [tarides/sudo-proxy](https://github.com/tarides/sudo-proxy)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Run privileged commands locally or over SSH, each gated by a single-keypress human approval before sudo, with audit logging and no stored password.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tarides - sudo-proxy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
