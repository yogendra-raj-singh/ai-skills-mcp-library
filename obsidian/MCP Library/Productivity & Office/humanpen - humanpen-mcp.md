---
type: mcp
category: Productivity & Office
name: humanpen/humanpen-mcp
repo: humanpen/humanpen-mcp
official: true
source: https://github.com/humanpen/humanpen-mcp
tags: [mcp, productivity-office]
---

# humanpen/humanpen-mcp

> [!info] Small context
> Document-level AI text humanizer: rewrite whole .docx or .pptx files, selected passages or Turnitin/iThenticate-flagged text in place, preserving formatting.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [humanpen/humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Document-level AI text humanizer: rewrite whole .docx or .pptx files, selected passages or Turnitin/iThenticate-flagged text in place, preserving formatting.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "humanpen - humanpen-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
