---
type: mcp
category: Smart Home & IoT
name: altinoren/utopia
repo: altinoren/Utopia
official: false
source: https://github.com/altinoren/Utopia
tags: [mcp, smart-home-iot]
---

# altinoren/utopia

> [!info] Small context
> Simulated smart home and lifestyle devices for testing an agent's reasoning and discovery capabilities.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [altinoren/utopia](https://github.com/altinoren/Utopia)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Simulated smart home and lifestyle devices for testing an agent's reasoning and discovery capabilities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "altinoren - utopia": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
