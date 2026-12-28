---
type: mcp
category: Media & Entertainment
name: zhitongblog/unflick
repo: zhitongblog/unflick
official: true
source: https://github.com/zhitongblog/unflick
tags: [mcp, media-entertainment]
---

# zhitongblog/unflick

> [!info] Small context
> Drive the unflick desktop video player over stdio (`unflick --mcp`): play local files, discs and 30+ streaming-site URLs, search and summarize transcripts with speaker diarization, generate subtitles locally with whisper.cpp, capture contact sheets and detect scenes, cut clips or GIFs, equalize audio, cast via DLNA, and search a media library.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [zhitongblog/unflick](https://github.com/zhitongblog/unflick)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Drive the unflick desktop video player over stdio (`unflick --mcp`): play local files, discs and 30+ streaming-site URLs, search and summarize transcripts with speaker diarization, generate subtitles locally with whisper.cpp, capture contact sheets and detect scenes, cut clips or GIFs, equalize audio, cast via DLNA, and search a media library.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zhitongblog - unflick": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
