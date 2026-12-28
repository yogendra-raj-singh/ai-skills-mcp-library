---
type: mcp
category: Communication & Translation
name: RaiGanja/kaeris-mcp
repo: RaiGanja/kaeris-mcp
official: false
source: https://github.com/RaiGanja/kaeris-mcp
tags: [mcp, communication-translation]
---

# RaiGanja/kaeris-mcp

> [!info] Small context
> Translate app string files (JSON, .arb, .po, .strings, Android XML) into 46 languages with placeholder-safe, reproducible output.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [RaiGanja/kaeris-mcp](https://github.com/RaiGanja/kaeris-mcp)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Translate app string files (JSON, .arb, .po, .strings, Android XML) into 46 languages with placeholder-safe, reproducible output.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "raiganja - kaeris-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
