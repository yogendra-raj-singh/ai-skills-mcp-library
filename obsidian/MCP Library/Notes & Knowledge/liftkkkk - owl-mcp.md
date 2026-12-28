---
type: mcp
category: Notes & Knowledge
name: liftkkkk/owl-mcp
repo: liftkkkk/owl-mcp
official: false
source: https://github.com/liftkkkk/owl-mcp
tags: [mcp, notes-knowledge]
---

# liftkkkk/owl-mcp

> [!info] Small context
> Work with OWL/TTL/RDF ontologies: SPARQL queries, HermiT/Pellet reasoning and CRUD operations on knowledge graphs.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [liftkkkk/owl-mcp](https://github.com/liftkkkk/owl-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Work with OWL/TTL/RDF ontologies: SPARQL queries, HermiT/Pellet reasoning and CRUD operations on knowledge graphs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "liftkkkk - owl-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
