---
type: mcp
category: Travel & Maps
name: iplocate/mcp-server-iplocate
repo: iplocate/mcp-server-iplocate
official: true
source: https://github.com/iplocate/mcp-server-iplocate
tags: [mcp, travel-maps]
---

# iplocate/mcp-server-iplocate

> [!info] Small context
> Look up IP geolocation and network information, detect proxies and VPNs, and find abuse contacts using IPLocate.io.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [iplocate/mcp-server-iplocate](https://github.com/iplocate/mcp-server-iplocate)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Look up IP geolocation and network information, detect proxies and VPNs, and find abuse contacts using IPLocate.io.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "iplocate - mcp-server-iplocate": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
