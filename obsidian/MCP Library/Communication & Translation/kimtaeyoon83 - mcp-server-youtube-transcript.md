---
type: mcp
category: Communication & Translation
name: kimtaeyoon83/mcp-server-youtube-transcript
repo: kimtaeyoon83/mcp-server-youtube-transcript
official: false
source: https://github.com/kimtaeyoon83/mcp-server-youtube-transcript
tags: [mcp, communication-translation]
---

# kimtaeyoon83/mcp-server-youtube-transcript

> [!info] Small context
> Fetch YouTube subtitles and transcripts for AI analysis.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [kimtaeyoon83/mcp-server-youtube-transcript](https://github.com/kimtaeyoon83/mcp-server-youtube-transcript)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Fetch YouTube subtitles and transcripts for AI analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kimtaeyoon83 - mcp-server-youtube-transcript": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
