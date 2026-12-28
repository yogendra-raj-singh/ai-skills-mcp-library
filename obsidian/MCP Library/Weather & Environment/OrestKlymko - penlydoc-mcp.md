---
type: mcp
category: Weather & Environment
name: OrestKlymko/penlydoc-mcp
repo: OrestKlymko/penlydoc-mcp
official: true
source: https://github.com/OrestKlymko/penlydoc-mcp
tags: [mcp, weather-environment]
---

# OrestKlymko/penlydoc-mcp

> [!info] Small context
> EU e-signature (PenlyDoc): send PDFs for signature from templates or files, track who signed, send reminders and download sealed PDFs (PAdES) with a certificate of completion.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [OrestKlymko/penlydoc-mcp](https://github.com/OrestKlymko/penlydoc-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Agreements & Coordination

## What it does
EU e-signature (PenlyDoc): send PDFs for signature from templates or files, track who signed, send reminders and download sealed PDFs (PAdES) with a certificate of completion.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "orestklymko - penlydoc-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
