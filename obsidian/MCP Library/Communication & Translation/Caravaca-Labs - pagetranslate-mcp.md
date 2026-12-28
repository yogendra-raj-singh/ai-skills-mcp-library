---
type: mcp
category: Communication & Translation
name: Caravaca-Labs/pagetranslate-mcp
repo: Caravaca-Labs/pagetranslate-mcp
official: true
source: https://github.com/Caravaca-Labs/pagetranslate-mcp
tags: [mcp, communication-translation]
---

# Caravaca-Labs/pagetranslate-mcp

> [!info] Small context
> Translate local PDF, scanned PDF, DOCX and EPUB files into 70+ languages with PageTranslate and get the same kind of file back with its layout kept; uploading returns the exact price before anything is charged.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [Caravaca-Labs/pagetranslate-mcp](https://github.com/Caravaca-Labs/pagetranslate-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Translation Services

## What it does
Translate local PDF, scanned PDF, DOCX and EPUB files into 70+ languages with PageTranslate and get the same kind of file back with its layout kept; uploading returns the exact price before anything is charged.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "caravaca-labs - pagetranslate-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
