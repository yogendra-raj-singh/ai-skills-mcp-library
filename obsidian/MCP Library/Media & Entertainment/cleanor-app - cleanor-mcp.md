---
type: mcp
category: Media & Entertainment
name: cleanor-app/cleanor-mcp
repo: cleanor-app/cleanor-mcp
official: true
source: https://github.com/cleanor-app/cleanor-mcp
tags: [mcp, media-entertainment]
---

# cleanor-app/cleanor-mcp

> [!info] Small context
> Image optimization and conversion, SVG QR codes, Cleanor Labs storage and image-format data, and dev utilities such as hashes, UUIDs, JWT decoding and regex.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [cleanor-app/cleanor-mcp](https://github.com/cleanor-app/cleanor-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Image optimization and conversion, SVG QR codes, Cleanor Labs storage and image-format data, and dev utilities such as hashes, UUIDs, JWT decoding and regex.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cleanor-app - cleanor-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
