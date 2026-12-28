---
type: mcp
category: Media & Entertainment
name: sunriseapps/imagesorcery-mcp
repo: sunriseapps/imagesorcery-mcp
official: false
source: https://github.com/sunriseapps/imagesorcery-mcp
tags: [mcp, media-entertainment]
---

# sunriseapps/imagesorcery-mcp

> [!info] Small context
> Computer vision-based image recognition and editing tools.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [sunriseapps/imagesorcery-mcp](https://github.com/sunriseapps/imagesorcery-mcp)
- **Official / reference server:** —
- **Listed under:** Multimedia Process

## What it does
Computer vision-based image recognition and editing tools.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sunriseapps - imagesorcery-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
