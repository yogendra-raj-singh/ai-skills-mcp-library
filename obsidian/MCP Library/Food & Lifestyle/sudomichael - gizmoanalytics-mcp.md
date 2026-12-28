---
type: mcp
category: Food & Lifestyle
name: sudomichael/gizmoanalytics-mcp
repo: sudomichael/gizmoanalytics-mcp
official: false
source: https://github.com/sudomichael/gizmoanalytics-mcp
tags: [mcp, food-lifestyle]
---

# sudomichael/gizmoanalytics-mcp

> [!info] Small context
> Cookieless web analytics with Gizmo Analytics: framework-aware setup, traffic queries, site summaries, traffic-change explanations and anomaly detection.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [sudomichael/gizmoanalytics-mcp](https://github.com/sudomichael/gizmoanalytics-mcp)
- **Official / reference server:** —
- **Listed under:** Monitoring

## What it does
Cookieless web analytics with Gizmo Analytics: framework-aware setup, traffic queries, site summaries, traffic-change explanations and anomaly detection.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sudomichael - gizmoanalytics-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
