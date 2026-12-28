---
type: mcp
category: Communication & Translation
name: symbionix-sl/airstrings-cli
repo: symbionix-sl/airstrings-cli
official: false
source: https://github.com/symbionix-sl/airstrings-cli
tags: [mcp, communication-translation]
---

# symbionix-sl/airstrings-cli

> [!info] Small context
> Manage app strings, locales and A/B string variants, then publish Ed25519-signed string bundles for over-the-air text updates in iOS, Android, web and React Native apps.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [symbionix-sl/airstrings-cli](https://github.com/symbionix-sl/airstrings-cli)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Manage app strings, locales and A/B string variants, then publish Ed25519-signed string bundles for over-the-air text updates in iOS, Android, web and React Native apps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "symbionix-sl - airstrings-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
