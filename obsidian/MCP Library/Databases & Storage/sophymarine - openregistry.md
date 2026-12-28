---
type: mcp
category: Databases & Storage
name: sophymarine/openregistry
repo: sophymarine/openregistry
official: true
source: https://github.com/sophymarine/openregistry
tags: [mcp, databases-storage]
---

# sophymarine/openregistry

> [!info] Small context
> Live and raw company profiles, officers, shareholders, financials and filings directly from 90+ official government registries.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [sophymarine/openregistry](https://github.com/sophymarine/openregistry)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Live and raw company profiles, officers, shareholders, financials and filings directly from 90+ official government registries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sophymarine - openregistry": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
