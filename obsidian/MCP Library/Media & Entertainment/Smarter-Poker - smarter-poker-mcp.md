---
type: mcp
category: Media & Entertainment
name: Smarter-Poker/smarter-poker-mcp
repo: Smarter-Poker/smarter-poker-mcp
official: true
source: https://github.com/Smarter-Poker/smarter-poker-mcp
tags: [mcp, media-entertainment]
---

# Smarter-Poker/smarter-poker-mcp

> [!info] Small context
> 26 poker math, 100BB 6-Max GTO preflop range, Malmuth-Harville ICM ($EV), Pot-Limit Omaha (PLO) max-bet, live North American cardroom directory, and Official TDA / Robert's Rules of Poker floor ruling tools for [Smarter.Poker](https://smarter.poker).

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [Smarter-Poker/smarter-poker-mcp](https://github.com/Smarter-Poker/smarter-poker-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
26 poker math, 100BB 6-Max GTO preflop range, Malmuth-Harville ICM ($EV), Pot-Limit Omaha (PLO) max-bet, live North American cardroom directory, and Official TDA / Robert's Rules of Poker floor ruling tools for [Smarter.Poker](https://smarter.poker).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smarter-poker - smarter-poker-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
