<p align="center"><img src="assets/logo.svg" width="72" height="72" alt="Rizamo"></p>

# Rizamo MCP server

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/rizamohq/rizamo-mcp) [![Rizamo MCP connector](https://glama.ai/mcp/connectors/com.rizamo/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.rizamo/mcp)

Publish, schedule and analyze social posts on Instagram, Facebook, TikTok, Threads, LinkedIn, YouTube, Google Business Profile, Pinterest, X, Bluesky, Telegram, Discord, Mastodon and Slack from your AI agent, and answer comments and messages.

```text
https://mcp.rizamo.com/mcp
```

Remote server, streamable HTTP. Your agent signs in with OAuth: you approve it in the browser and choose the profiles it can reach. An API key works too. Rizamo hosts the server, so there is nothing to install or run: this repository holds the setup for each client and the files directories read.

Free for 2 social accounts, with unlimited posts, profiles, seats and agents, and the API and MCP included. No card. Then [per account](https://rizamo.com/pricing/).

## Connect

### Claude

Rizamo is in Claude's connectors directory. [Add to Claude](https://claude.ai/directory/rizamo), or:

1. In Claude, open Customize, then Connectors, search Rizamo and connect.
2. Sign in to Rizamo and choose the profiles Claude can use.
3. In any chat, turn it on from + then Connectors.

If the directory does not show Rizamo, add it as a custom connector instead: in Connectors, choose Add custom connector, name it Rizamo and paste the server URL.

### ChatGPT

Rizamo is in ChatGPT's plugins. [Add to ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af34eba7a2881919b6ff5f8abb657eb), or:

1. Connect your social accounts in Rizamo first: the ChatGPT plugin uses them, and you add more in the web app.
2. In ChatGPT, open Plugins, search Rizamo and connect.
3. Sign in to Rizamo and choose the profiles ChatGPT can use.
4. Type @Rizamo in a chat.

Or add it as a custom MCP server, which can also send links to connect accounts: open chatgpt.com/plugins, choose + and then Add custom MCP server, paste the server URL and pick OAuth.

### Claude Code

```sh
claude mcp add --transport http --scope user rizamo https://mcp.rizamo.com/mcp
```

Then run `/mcp` to sign in. `--scope user` adds Rizamo to every project, not only the folder you run it in.

### Codex

```sh
codex mcp add rizamo --url https://mcp.rizamo.com/mcp
```

Codex opens the sign-in for you.

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=rizamo&config=eyJ1cmwiOiJodHRwczovL21jcC5yaXphbW8uY29tL21jcCJ9), or add Rizamo to `~/.cursor/mcp.json` (or `.cursor/mcp.json` for one project), then open Cursor Settings, then MCP, and sign in:

```json
{
  "mcpServers": {
    "rizamo": {
      "url": "https://mcp.rizamo.com/mcp"
    }
  }
}
```

### VS Code

1. Run Chat: Open Customizations, open MCP Servers and choose Add Server, then HTTP.
2. Paste the server URL, name it rizamo, then choose Global and Copilot Global.
3. Sign in to Rizamo when VS Code asks and choose the profiles Copilot can use.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=rizamo&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.rizamo.com%2Fmcp%22%2C%22oauthScopes%22%3A%5B%22accounts%3Aread%22%2C%22accounts%3Awrite%22%2C%22fields%3Aread%22%2C%22fields%3Awrite%22%2C%22posts%3Aread%22%2C%22posts%3Awrite%22%2C%22media%3Aread%22%2C%22media%3Awrite%22%2C%22inbox%3Aread%22%2C%22inbox%3Awrite%22%2C%22links%3Aread%22%2C%22links%3Awrite%22%2C%22analytics%3Aread%22%2C%22automations%3Aread%22%2C%22automations%3Awrite%22%2C%22events%3Aread%22%2C%22webhooks%3Aread%22%2C%22webhooks%3Awrite%22%2C%22offline_access%22%5D%7D)

Or add it to `.kiro/settings/mcp.json` in a workspace, or `~/.kiro/settings/mcp.json` for all of them, then sign in to Rizamo when Kiro opens the browser:

```json
{
  "mcpServers": {
    "rizamo": {
      "url": "https://mcp.rizamo.com/mcp",
      "oauthScopes": [
        "accounts:read",
        "accounts:write",
        "fields:read",
        "fields:write",
        "posts:read",
        "posts:write",
        "media:read",
        "media:write",
        "inbox:read",
        "inbox:write",
        "links:read",
        "links:write",
        "analytics:read",
        "automations:read",
        "automations:write",
        "events:read",
        "webhooks:read",
        "webhooks:write",
        "offline_access"
      ]
    }
  }
}
```

Keep `oauthScopes`: without it, Kiro asks only for sign-in scopes and the agent sees no tools.

### Gemini CLI

```sh
gemini mcp add --transport http rizamo https://mcp.rizamo.com/mcp
```

Then run `/mcp auth rizamo` to sign in. Or install this repository as an extension:

```sh
gemini extensions install https://github.com/rizamohq/rizamo-mcp
```

### Cline

Add Rizamo to Cline's MCP settings, then choose Authorize OAuth for it and sign in:

```json
{
  "mcpServers": {
    "rizamo": {
      "type": "streamableHttp",
      "url": "https://mcp.rizamo.com/mcp"
    }
  }
}
```

With the Cline CLI: `cline mcp add rizamo https://mcp.rizamo.com/mcp --transport http`.

### OpenClaw

```sh
openclaw plugins install clawhub:rizamo-mcp
```

Start a new session, then open Settings, then MCP, and choose Sign in for Rizamo. The plugin adds the server and the Rizamo skill.

### Any other client

Paste the server URL into any client that supports remote MCP servers with OAuth. To skip the sign-in, create an API key in Rizamo under Developers and send it as a header:

```text
Authorization: Bearer rz_live_...
```

## Agent skill

For agents that load skills (Claude Code, Codex, Cursor, OpenClaw and others), [skills/rizamo](skills/rizamo/SKILL.md) teaches the steps to publish or schedule a post, see how posts did, answer comments and send regular reports, through this server or the REST API. OpenClaw's plugin above includes it.

```sh
npx skills add rizamohq/rizamo-mcp
```

## What your agent can do

- Publish now or schedule reels, carousels, stories, videos and feed posts, with each network's media and text rules checked before a post goes out.
- Use each profile's queue of posting times.
- Read views, reach, engagement and followers for any period against the one before, rank every post, and see who the audience is.
- Read open comments and messages in one list, reply, hide or delete comments, and send a private message to people who comment a keyword.
- Make short links that count their clicks.
- Tell the people who build Rizamo when something fails or is missing.

Your agent shows you what it will do and waits for your yes before it publishes, replies or deletes, unless you ask it to act on its own. You can remove its access at any time in Rizamo.

## Links

- [Docs](https://docs.rizamo.com/connect-an-agent), and as text for agents: [llms.txt](https://docs.rizamo.com/llms.txt)
- [Website](https://rizamo.com/agents/)
- [Status](https://status.rizamo.com)
- [Privacy policy](https://rizamo.com/legal/privacy/) and [terms](https://rizamo.com/legal/terms/)
- Support: hi@rizamo.com
- Official MCP Registry: `com.rizamo/mcp`

The files here are under the MIT license. The Rizamo name and logo are not.
