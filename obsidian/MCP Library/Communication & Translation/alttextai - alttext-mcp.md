---
type: mcp
category: Communication & Translation
name: alttextai/alttext-mcp
repo: alttextai/alttext-mcp
official: true
source: https://github.com/alttextai/alttext-mcp
tags: [mcp, communication-translation]
---

# alttextai/alttext-mcp

> [!info] Small context
> Generate and translate image alt text and manage an AltText.ai image library.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [alttextai/alttext-mcp](https://github.com/alttextai/alttext-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Marketing

## What it does
Generate and translate image alt text and manage an AltText.ai image library.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alttextai - alttext-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
