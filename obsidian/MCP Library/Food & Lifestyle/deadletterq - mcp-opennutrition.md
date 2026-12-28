---
type: mcp
category: Food & Lifestyle
name: deadletterq/mcp-opennutrition
repo: deadletterq/mcp-opennutrition
official: false
source: https://github.com/deadletterq/mcp-opennutrition
tags: [mcp, food-lifestyle]
---

# deadletterq/mcp-opennutrition

> [!info] Small context
> Local search of foods, nutrition facts and barcodes in the OpenNutrition database.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [deadletterq/mcp-opennutrition](https://github.com/deadletterq/mcp-opennutrition)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Local search of foods, nutrition facts and barcodes in the OpenNutrition database.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "deadletterq - mcp-opennutrition": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
