---
type: mcp
category: Smart Home & IoT
name: yonlandwu/chinese-almanac-mcp
repo: yonlandwu/chinese-almanac-mcp
official: false
source: https://github.com/yonlandwu/chinese-almanac-mcp
tags: [mcp, smart-home-iot]
---

# yonlandwu/chinese-almanac-mcp

> [!info] Small context
> Chinese almanac (Tung Shing): daily readings, hour-pillar luck ratings, NASA JPL-based solar terms, auspicious dates, zodiac horoscopes and lucky hours.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [yonlandwu/chinese-almanac-mcp](https://github.com/yonlandwu/chinese-almanac-mcp)
- **Official / reference server:** —
- **Listed under:** Art & Culture

## What it does
Chinese almanac (Tung Shing): daily readings, hour-pillar luck ratings, NASA JPL-based solar terms, auspicious dates, zodiac horoscopes and lucky hours.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yonlandwu - chinese-almanac-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
