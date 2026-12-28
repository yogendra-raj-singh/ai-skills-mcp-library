---
type: mcp
category: Travel & Maps
name: ipfind/ipfind-mcp-server
repo: ipfind/ipfind-mcp-server
official: false
source: https://github.com/ipfind/ipfind-mcp-server
tags: [mcp, travel-maps]
---

# ipfind/ipfind-mcp-server

> [!info] Small context
> IP address geolocation using the IP Find API.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [ipfind/ipfind-mcp-server](https://github.com/ipfind/ipfind-mcp-server)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
IP address geolocation using the IP Find API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ipfind - ipfind-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
