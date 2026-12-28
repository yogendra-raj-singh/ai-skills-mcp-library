---
type: mcp
category: Weather & Environment
name: ark-forge/arkforge-mcp
repo: ark-forge/arkforge-mcp
official: false
source: https://github.com/ark-forge/arkforge-mcp
tags: [mcp, weather-environment]
---

# ark-forge/arkforge-mcp

> [!info] Small context
> Third-party certifying proxy that signs any HTTP call with an independent Ed25519 signature, RFC 3161 timestamp and Sigstore Rekor anchor.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [ark-forge/arkforge-mcp](https://github.com/ark-forge/arkforge-mcp)
- **Official / reference server:** —
- **Listed under:** Security

## What it does
Third-party certifying proxy that signs any HTTP call with an independent Ed25519 signature, RFC 3161 timestamp and Sigstore Rekor anchor.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ark-forge - arkforge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
