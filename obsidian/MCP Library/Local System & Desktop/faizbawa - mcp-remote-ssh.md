---
type: mcp
category: Local System & Desktop
name: faizbawa/mcp-remote-ssh
repo: faizbawa/mcp-remote-ssh
official: false
source: https://github.com/faizbawa/mcp-remote-ssh
tags: [mcp, local-system-desktop]
---

# faizbawa/mcp-remote-ssh

> [!info] Small context
> SSH access with persistent sessions, SFTP and port forwarding, with secrets injected via stdin and redacted from output before reaching the LLM.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [faizbawa/mcp-remote-ssh](https://github.com/faizbawa/mcp-remote-ssh)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
SSH access with persistent sessions, SFTP and port forwarding, with secrets injected via stdin and redacted from output before reaching the LLM.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "faizbawa - mcp-remote-ssh": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
