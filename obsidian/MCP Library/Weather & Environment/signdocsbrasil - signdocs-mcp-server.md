---
type: mcp
category: Weather & Environment
name: signdocsbrasil/signdocs-mcp-server
repo: signdocsbrasil/signdocs-mcp-server
official: true
source: https://github.com/signdocsbrasil/signdocs-mcp-server
tags: [mcp, weather-environment]
---

# signdocsbrasil/signdocs-mcp-server

> [!info] Small context
> Brazilian e-signature (SignDocs Brasil): create signing sessions and multi-signer envelopes, upload and download documents, verify signatures, and manage webhooks. ICP-Brasil digital certificates, facial biometrics and OTP, under MP 2.200-2. Local stdio via `npx -y @signdocs-brasil/mcp-server`, or the hosted HTTP endpoint.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [signdocsbrasil/signdocs-mcp-server](https://github.com/signdocsbrasil/signdocs-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Agreements & Coordination

## What it does
Brazilian e-signature (SignDocs Brasil): create signing sessions and multi-signer envelopes, upload and download documents, verify signatures, and manage webhooks. ICP-Brasil digital certificates, facial biometrics and OTP, under MP 2.200-2. Local stdio via `npx -y @signdocs-brasil/mcp-server`, or the hosted HTTP endpoint.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "signdocsbrasil - signdocs-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
