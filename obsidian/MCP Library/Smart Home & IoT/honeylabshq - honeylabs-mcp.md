---
type: mcp
category: Smart Home & IoT
name: honeylabshq/honeylabs-mcp
repo: honeylabshq/honeylabs-mcp
official: false
source: https://github.com/honeylabshq/honeylabs-mcp
tags: [mcp, smart-home-iot]
---

# honeylabshq/honeylabs-mcp

> [!info] Small context
> Honeypot threat intelligence from a sensor network: IP reputation, scanner classification, CVE probing trends and JA4, JA4H and HASSH fingerprints.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [honeylabshq/honeylabs-mcp](https://github.com/honeylabshq/honeylabs-mcp)
- **Official / reference server:** —
- **Listed under:** Security

## What it does
Honeypot threat intelligence from a sensor network: IP reputation, scanner classification, CVE probing trends and JA4, JA4H and HASSH fingerprints.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "honeylabshq - honeylabs-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
