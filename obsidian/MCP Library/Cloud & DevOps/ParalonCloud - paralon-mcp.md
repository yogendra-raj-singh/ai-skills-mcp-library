---
type: mcp
category: Cloud & DevOps
name: ParalonCloud/paralon-mcp
repo: ParalonCloud/paralon-mcp
official: true
source: https://github.com/ParalonCloud/paralon-mcp
tags: [mcp, cloud-devops]
---

# ParalonCloud/paralon-mcp

> [!info] Small context
> Rent GPUs by the minute from an agent (list GPUs with price and VRAM, start a rental over JupyterLab or SSH or with an app such as ComfyUI, stop it), and for GPU providers manage their own nodes, prices and earnings.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [ParalonCloud/paralon-mcp](https://github.com/ParalonCloud/paralon-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Rent GPUs by the minute from an agent (list GPUs with price and VRAM, start a rental over JupyterLab or SSH or with an app such as ComfyUI, stop it), and for GPU providers manage their own nodes, prices and earnings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "paraloncloud - paralon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
