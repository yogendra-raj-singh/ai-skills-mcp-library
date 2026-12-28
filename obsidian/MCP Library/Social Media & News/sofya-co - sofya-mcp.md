---
type: mcp
category: Social Media & News
name: sofya-co/sofya-mcp
repo: sofya-co/sofya-mcp
official: true
source: https://github.com/sofya-co/sofya-mcp
tags: [mcp, social-media-news]
---

# sofya-co/sofya-mcp

> [!info] Small context
> Web tools via the Sofya API: full-content web search, URL and PDF fetching as Markdown, prompt-based data extraction and cited multi-source deep research.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [sofya-co/sofya-mcp](https://github.com/sofya-co/sofya-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Web tools via the Sofya API: full-content web search, URL and PDF fetching as Markdown, prompt-based data extraction and cited multi-source deep research.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sofya-co - sofya-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
