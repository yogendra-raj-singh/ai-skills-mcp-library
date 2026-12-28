---
type: mcp
category: Local System & Desktop
name: HasanJahidul/terminal-history-mcp
repo: HasanJahidul/terminal-history-mcp
official: false
source: https://github.com/HasanJahidul/terminal-history-mcp
tags: [mcp, local-system-desktop]
---

# HasanJahidul/terminal-history-mcp

> [!info] Small context
> Local full-text search over zsh, bash and fish history, with secret redaction and optional capture of cwd, exit code and duration.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [HasanJahidul/terminal-history-mcp](https://github.com/HasanJahidul/terminal-history-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Local full-text search over zsh, bash and fish history, with secret redaction and optional capture of cwd, exit code and duration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasanjahidul - terminal-history-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
