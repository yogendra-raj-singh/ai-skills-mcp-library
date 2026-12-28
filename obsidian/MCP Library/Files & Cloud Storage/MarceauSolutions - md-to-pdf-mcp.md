---
type: mcp
category: Files & Cloud Storage
name: MarceauSolutions/md-to-pdf-mcp
repo: MarceauSolutions/md-to-pdf-mcp
official: false
source: https://github.com/MarceauSolutions/md-to-pdf-mcp
tags: [mcp, files-cloud-storage]
---

# MarceauSolutions/md-to-pdf-mcp

> [!info] Small context
> Convert Markdown files to PDF with customizable themes, headers, footers and styling.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [MarceauSolutions/md-to-pdf-mcp](https://github.com/MarceauSolutions/md-to-pdf-mcp)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Convert Markdown files to PDF with customizable themes, headers, footers and styling.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "marceausolutions - md-to-pdf-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
