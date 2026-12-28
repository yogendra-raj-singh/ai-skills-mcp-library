---
type: mcp
category: Health & Fitness
name: Mason-Levyy/myfitnesspal-mcp
repo: Mason-Levyy/myfitnesspal-mcp
official: false
source: https://github.com/Mason-Levyy/myfitnesspal-mcp
tags: [mcp, health-fitness]
---

# Mason-Levyy/myfitnesspal-mcp

> [!info] Small context
> Read and write your MyFitnessPal diary: search foods with macros, log meals, weight, water, and exercise, and chart nutrition trends.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [Mason-Levyy/myfitnesspal-mcp](https://github.com/Mason-Levyy/myfitnesspal-mcp)
- **Official / reference server:** —
- **Listed under:** Health & Wellness

## What it does
Read and write your MyFitnessPal diary: search foods with macros, log meals, weight, water, and exercise, and chart nutrition trends.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mason-levyy - myfitnesspal-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
