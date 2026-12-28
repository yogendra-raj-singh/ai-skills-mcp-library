---
type: mcp
category: Cloud & DevOps
name: imprezahost/impreza-mcp
repo: imprezahost/impreza-mcp
official: true
source: https://github.com/imprezahost/impreza-mcp
tags: [mcp, cloud-devops]
---

# imprezahost/impreza-mcp

> [!info] Small context
> Privacy-first, no-KYC offshore hosting an AI agent can run end to end: self-onboard an anonymous account (no e-mail), fund it in Bitcoin/Monero, deploy apps to managed VPSes with reviewed cold failover to another country, and manage domains/DNS + VPS lifecycle. Remote OAuth or `npx -y impreza-mcp`.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [imprezahost/impreza-mcp](https://github.com/imprezahost/impreza-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Privacy-first, no-KYC offshore hosting an AI agent can run end to end: self-onboard an anonymous account (no e-mail), fund it in Bitcoin/Monero, deploy apps to managed VPSes with reviewed cold failover to another country, and manage domains/DNS + VPS lifecycle. Remote OAuth or `npx -y impreza-mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "imprezahost - impreza-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
