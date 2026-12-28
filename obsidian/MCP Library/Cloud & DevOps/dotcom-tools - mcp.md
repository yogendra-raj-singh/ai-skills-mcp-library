---
type: mcp
category: Cloud & DevOps
name: dotcom-tools/mcp
repo: dotcom-tools/mcp
official: true
source: https://github.com/dotcom-tools/mcp
tags: [mcp, cloud-devops]
---

# dotcom-tools/mcp

> [!info] Small context
> Website and network tests from 30+ locations: page speed with Core Web Vitals and Lighthouse, ping, traceroute, DNS, web, mail and FTP servers, email blacklists and streaming, with a verdict per location. Hosted at `https://www.dotcom-tools.com/mcp` (OAuth or API key), or `npx -y @dotcom-tools/mcp`.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [dotcom-tools/mcp](https://github.com/dotcom-tools/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Website and network tests from 30+ locations: page speed with Core Web Vitals and Lighthouse, ping, traceroute, DNS, web, mail and FTP servers, email blacklists and streaming, with a verdict per location. Hosted at `https://www.dotcom-tools.com/mcp` (OAuth or API key), or `npx -y @dotcom-tools/mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dotcom-tools - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
