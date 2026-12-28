---
type: mcp
category: Travel & Maps
name: IPGeolocation/ipgeolocation-io-mcp
repo: IPGeolocation/ipgeolocation-io-mcp
official: true
source: https://github.com/IPGeolocation/ipgeolocation-io-mcp
tags: [mcp, travel-maps]
---

# IPGeolocation/ipgeolocation-io-mcp

> [!info] Small context
> Official IPGeolocation.io MCP server with 17 tools for IP geolocation, company information, ASN and network data, IP security (VPN, proxy, Tor, bot, hosting and spam detection), abuse contacts, time zones, astronomy, currency data and user-agent parsing. Runs over stdio and supports cached pagination for large results. `npx -y ipgeolocation-io-mcp@latest`

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [IPGeolocation/ipgeolocation-io-mcp](https://github.com/IPGeolocation/ipgeolocation-io-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Official IPGeolocation.io MCP server with 17 tools for IP geolocation, company information, ASN and network data, IP security (VPN, proxy, Tor, bot, hosting and spam detection), abuse contacts, time zones, astronomy, currency data and user-agent parsing. Runs over stdio and supports cached pagination for large results. `npx -y ipgeolocation-io-mcp@latest`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ipgeolocation - ipgeolocation-io-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
