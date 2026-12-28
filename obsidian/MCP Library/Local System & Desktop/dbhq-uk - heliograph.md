---
type: mcp
category: Local System & Desktop
name: dbhq-uk/heliograph
repo: dbhq-uk/heliograph
official: false
source: https://github.com/dbhq-uk/heliograph
tags: [mcp, local-system-desktop]
---

# dbhq-uk/heliograph

> [!info] Small context
> Run commands on machines you cannot SSH into, such as air-gapped or bastion-only hosts, via git, file shares or S3, with timestamped run logs.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [dbhq-uk/heliograph](https://github.com/dbhq-uk/heliograph)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Run commands on machines you cannot SSH into, such as air-gapped or bastion-only hosts, via git, file shares or S3, with timestamped run logs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dbhq-uk - heliograph": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
