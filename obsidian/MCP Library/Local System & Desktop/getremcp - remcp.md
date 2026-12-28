---
type: mcp
category: Local System & Desktop
name: getremcp/remcp
repo: getremcp/remcp
official: false
source: https://github.com/getremcp/remcp
tags: [mcp, local-system-desktop]
---

# getremcp/remcp

> [!info] Small context
> Secure remote MCP bridge to paired computers: files, terminal sessions, screenshots, search, processes, and binary transfers with outbound-only device agents.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [getremcp/remcp](https://github.com/getremcp/remcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Secure remote MCP bridge to paired computers: files, terminal sessions, screenshots, search, processes, and binary transfers with outbound-only device agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getremcp - remcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
