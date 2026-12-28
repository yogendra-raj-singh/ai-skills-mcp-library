---
type: mcp
category: Local System & Desktop
name: hypnosis/ssh-mcp-server
repo: hypnosis/ssh-mcp-server
official: false
source: https://github.com/hypnosis/ssh-mcp-server
tags: [mcp, local-system-desktop]
---

# hypnosis/ssh-mcp-server

> [!info] Small context
> Remote server work via the local OpenSSH client: run commands, transfer files with checksums, search logs and audit hosts, with destructive commands blocked.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [hypnosis/ssh-mcp-server](https://github.com/hypnosis/ssh-mcp-server)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Remote server work via the local OpenSSH client: run commands, transfer files with checksums, search logs and audit hosts, with destructive commands blocked.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hypnosis - ssh-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
