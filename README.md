# YouTube Transcript Agent Skill

Agent skill for using `youtube-transcript-agent`, the CLI and MCP toolkit that turns YouTube videos, playlists, and channels into transcript context.

## What It Does

This skill teaches an agent how to:

- fetch a single YouTube transcript
- download transcript ZIPs for channels and playlists
- poll async transcript jobs
- use the published `youtube-transcript-agent` npm package
- avoid leaking API keys into chat output

## Install

Install with an agent-skill installer that supports root `skill.md` repositories:

```bash
npx skills add https://github.com/fbetteo/youtube-transcript-agent-skill
```

## Requirements

Users need a YouTube Transcript API key.

The CLI defaults to the hosted production API, so normal users do not need to configure an API URL.

```bash
export YOUTUBE_TRANSCRIPT_API_KEY=<api_key>
```

PowerShell:

```powershell
$env:YOUTUBE_TRANSCRIPT_API_KEY="<api_key>"
```

## CLI Package

```bash
npx youtube-transcript-agent --help
```

NPM:

```text
https://www.npmjs.com/package/youtube-transcript-agent
```
