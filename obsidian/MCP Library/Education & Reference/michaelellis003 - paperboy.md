---
type: mcp
category: Education & Reference
name: michaelellis003/paperboy
repo: michaelellis003/paperboy
official: false
source: https://github.com/michaelellis003/paperboy
tags: [mcp, education-reference]
---

# michaelellis003/paperboy

> [!info] Small context
> Send research papers to Kindle or Kobo: search arXiv and OpenAlex, find related work, queue papers in Zotero and deliver PDFs via email or Dropbox.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [michaelellis003/paperboy](https://github.com/michaelellis003/paperboy)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Send research papers to Kindle or Kobo: search arXiv and OpenAlex, find related work, queue papers in Zotero and deliver PDFs via email or Dropbox.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "michaelellis003 - paperboy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
