---
type: mcp
category: Files & Cloud Storage
name: microsoft/markitdown
repo: microsoft/markitdown
official: true
source: https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp
tags: [mcp, files-cloud-storage]
---

# microsoft/markitdown

> [!info] Small context
> Convert many file formats, local or remote, to Markdown for LLMs using MarkItDown.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [microsoft/markitdown](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** File Systems

## What it does
Convert many file formats, local or remote, to Markdown for LLMs using MarkItDown.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "microsoft - markitdown": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
