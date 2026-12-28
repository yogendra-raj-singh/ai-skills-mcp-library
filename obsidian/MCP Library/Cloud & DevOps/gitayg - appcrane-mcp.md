---
type: mcp
category: Cloud & DevOps
name: gitayg/appcrane-mcp
repo: gitayg/appcrane-mcp
official: true
source: https://github.com/gitayg/appcrane-mcp
tags: [mcp, cloud-devops]
---

# gitayg/appcrane-mcp

> [!info] Small context
> Self-hosted, MCP-native deployment platform (AppCrane): AI agents deploy apps, manage secrets, read logs, and roll back on your own server. Enterprise SSO (SAML/OIDC/SCIM) and per-user audit.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [gitayg/appcrane-mcp](https://github.com/gitayg/appcrane-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Self-hosted, MCP-native deployment platform (AppCrane): AI agents deploy apps, manage secrets, read logs, and roll back on your own server. Enterprise SSO (SAML/OIDC/SCIM) and per-user audit.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gitayg - appcrane-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
