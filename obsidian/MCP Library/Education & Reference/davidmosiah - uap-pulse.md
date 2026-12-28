---
type: mcp
category: Education & Reference
name: davidmosiah/uap-pulse
repo: davidmosiah/uap-pulse
official: false
source: https://github.com/davidmosiah/uap-pulse
tags: [mcp, education-reference]
---

# davidmosiah/uap-pulse

> [!info] Small context
> Read-only search of declassified U.S. federal UAP/UFO records, with hotspots, timelines, a live map dataset and direct source links.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [davidmosiah/uap-pulse](https://github.com/davidmosiah/uap-pulse)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Read-only search of declassified U.S. federal UAP/UFO records, with hotspots, timelines, a live map dataset and direct source links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davidmosiah - uap-pulse": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
