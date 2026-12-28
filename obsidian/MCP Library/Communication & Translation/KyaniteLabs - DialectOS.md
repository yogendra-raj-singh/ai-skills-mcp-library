---
type: mcp
category: Communication & Translation
name: KyaniteLabs/DialectOS
repo: KyaniteLabs/DialectOS
official: false
source: https://github.com/KyaniteLabs/DialectOS
tags: [mcp, communication-translation]
---

# KyaniteLabs/DialectOS

> [!info] Small context
> Spanish dialect localization: translate and QA-check text across 25 regional variants with register control, structure preservation and quality gates.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [KyaniteLabs/DialectOS](https://github.com/KyaniteLabs/DialectOS)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Spanish dialect localization: translate and QA-check text across 25 regional variants with register control, structure preservation and quality gates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kyanitelabs - dialectos": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
