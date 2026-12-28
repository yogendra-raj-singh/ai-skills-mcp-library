---
type: mcp
category: Travel & Maps
name: briandconnelly/mcp-server-ipinfo
repo: briandconnelly/mcp-server-ipinfo
official: false
source: https://github.com/briandconnelly/mcp-server-ipinfo
tags: [mcp, travel-maps]
---

# briandconnelly/mcp-server-ipinfo

> [!info] Small context
> IP address geolocation and network information using the IPinfo API.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [briandconnelly/mcp-server-ipinfo](https://github.com/briandconnelly/mcp-server-ipinfo)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
IP address geolocation and network information using the IPinfo API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "briandconnelly - mcp-server-ipinfo": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
