---
type: mcp
category: Education & Reference
name: kimimgo/viznoir
repo: kimimgo/viznoir
official: false
source: https://github.com/kimimgo/viznoir
tags: [mcp, education-reference]
---

# kimimgo/viznoir

> [!info] Small context
> Scientific visualization for CFD, FEA and SPH: render, slice, contour, volume-render and animate OpenFOAM, VTK and CGNS data headlessly.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [kimimgo/viznoir](https://github.com/kimimgo/viznoir)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Scientific visualization for CFD, FEA and SPH: render, slice, contour, volume-render and animate OpenFOAM, VTK and CGNS data headlessly.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kimimgo - viznoir": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
