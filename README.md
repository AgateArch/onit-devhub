# Onit - DevHub

**Onit - DevHub** is a desktop work hub for Windows and macOS. It brings Jira, Azure DevOps, GitHub, GitLab, Bitbucket, and Jenkins into one local inbox with tray alerts, and it can expose that inbox to AI coding tools through a built-in local MCP server.

This repository holds documentation and setup guides for Onit - DevHub. The application source code is not published here. Development happens on GitLab, not on GitHub.

<p align="center">
  <img src="assets/images/onit-icon.png" alt="Onit - DevHub icon" width="96" height="96" />
</p>

## Demo

[Watch the 23-second demo](assets/video/onit-reddit-demo.mp4) of the local inbox, or open the video file in this repository.

![Onit - DevHub inbox with the desktop status widget](assets/images/onit-hero.png)

## Screenshots

![Inbox across connected providers](assets/images/onit-inbox.png)

![All work view with search and filters](assets/images/onit-all-work.png)

![Issue detail with comments](assets/images/onit-issue-detail.png)

![Failed Jenkins build detail](assets/images/onit-build-detail.png)

![Desktop status widget](assets/images/onit-widget.png)


- Product page: https://agatearch.com/onit/
- Local MCP reference: https://agatearch.com/onit/mcp/
- Integrations: https://agatearch.com/onit/integrations/
- Comparisons: https://agatearch.com/onit/compare/
- Privacy policy: https://agatearch.com/onit/privacy/

## Download

- Microsoft Store: https://apps.microsoft.com/detail/9N3DRHFR678F
- Mac App Store: https://apps.apple.com/us/app/onit-devhub/id6817699140?mt=12

Onit - DevHub is a free download with a 180-day full evaluation. After the evaluation, live monitoring continues with a monthly or yearly store subscription. Organization licenses can be activated on supported Windows / Microsoft Store builds.

## Features

- One inbox for assignments, review requests, mentions, and CI events across every connected provider
- Tray or menu bar status, an optional floating desktop widget, snooze, quiet hours, and pause
- Comment, assign, and transition from the desktop where the provider supports it
- CI monitoring for Jenkins, GitLab pipelines, and Azure DevOps builds
- Offline demo with sample data
- Provider credentials and cached work data stay in local secure storage on your device. There is no Onit cloud account for core monitoring.

## Integrations

| Provider | What Onit - DevHub monitors |
| --- | --- |
| Jira Cloud and Data Center | Assigned, authored, and watched issues, sprints, comments, transitions |
| Azure DevOps Services and Server | Work items, pull requests, builds |
| GitHub.com and GitHub Enterprise Server | Assigned issues, review requests, authored pull requests, checks |
| GitLab.com and Self-Managed | Issues, merge requests, review requests, pipelines |
| Bitbucket Cloud and Data Center | Pull requests and review activity |
| Jenkins | Job status and personal or watched runs |

## Local MCP server for AI tools

Onit - DevHub can run a Model Context Protocol server on your computer so Cursor, Claude Desktop, Claude Code, Gemini CLI, and other MCP clients can query your work without receiving your provider tokens.

- **Loopback only.** The server binds to `127.0.0.1` and is not reachable from the network.
- **Local bearer token.** Every request must carry the token shown in Onit Settings. The server refuses requests when no token is configured.
- **Streamable HTTP** at `/mcp` (MCP spec `2025-03-26`). The default port is `48199`; if it is taken, Onit picks the next free port and shows the live URL in Settings.
- **Cache-first reads.** Read tools accept `source` (`cache`, `auto`, `live`) and review tools accept `maxAgeSeconds`, so repeated questions reuse recent data instead of refetching.
- **Writes are opt-in.** Commenting, assigning, transitioning, and queueing builds stay off until you enable them.

### Setup

1. Install Onit - DevHub and connect at least one provider.
2. Open **Settings → MCP**, enable the local server, and click **Copy MCP config (JSON)**.
3. Add the `onit` entry to your client:

```json
{
  "mcpServers": {
    "onit": {
      "url": "http://127.0.0.1:48199/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_LOCAL_ONIT_TOKEN"
      }
    }
  }
}
```

Use the port and token from Onit Settings if they differ. Never put provider API tokens in this file.

| Client | Config location |
| --- | --- |
| Cursor | `~/.cursor/mcp.json` |
| Claude Desktop | Settings → Developer → Edit Config (`claude_desktop_config.json`) |
| Claude Code | Claude Code MCP configuration (HTTP server with the bearer header) |
| Antigravity / Gemini CLI | `~/.gemini/config/mcp_config.json` or `.agents/mcp_config.json` |

## Frequently asked questions

**Does the AI agent ever see my Jira or GitHub token?**
No. The agent authenticates to Onit with the local MCP token, and Onit uses the provider credentials already stored on the device.

**Can another machine call the MCP server?**
No. The listener accepts loopback connections only.

**Is this legal-ops Onit, the Mac Onit sidebar, or mcpmarket "Onit"?**
No. Onit - DevHub is a desktop work hub by Agate Arch Technologies LLC and is unrelated to other products named Onit.

## Support and feedback

GitHub issues are turned off for this repository. Please do not file bugs or feature requests here.

- Development project: [gitlab.com/agatearch/onit](https://gitlab.com/agatearch/onit)
- Bugs, feature requests, and private support: info@agatearch.com

## About

Onit - DevHub is published by [Agate Arch Technologies LLC](https://agatearch.com/), a software studio in Spokane, Washington. © Agate Arch Technologies LLC. All rights reserved. Jira, Azure DevOps, GitHub, GitLab, Bitbucket, and Jenkins are trademarks of their respective owners.
