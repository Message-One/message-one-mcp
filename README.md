<p align="center"><img src="assets/icon.svg" width="72" alt="Message One"></p>

# Message One MCP server

Run your WhatsApp, Instagram and inbox automation from Claude, ChatGPT, Cursor or any MCP client.

[Message One](https://messageone.in) is a chat and call automation tool for businesses: WhatsApp broadcasts, Instagram comment to DM, one shared inbox for every channel, an AI agent that answers in English and Hindi, and Voice AI for phone calls. This MCP server lets your AI assistant work inside your Message One account. Ask in plain words, and it finds contacts, reads and replies to chats, drafts broadcasts and pulls stats.

This repository holds the connection details and registry files. The server itself is hosted by Message One, so there is nothing to install or run.

## Connect

| | |
|---|---|
| Server URL | `https://app.messageone.in/mcp/messages` |
| Transport | Streamable HTTP |
| Sign in | OAuth 2.1. Your client opens a Message One sign in page, you pick the workspace, and the client acts only on that workspace. |
| Who can connect | Workspace owners and admins |
| Official MCP Registry | `in.messageone/message-one` |

You need a Message One account. The free plan works: [sign up at app.messageone.in](https://app.messageone.in).

### Claude (claude.ai and Claude Desktop)

Settings, Connectors, Add custom connector. Paste `https://app.messageone.in/mcp/messages` and sign in.

### Claude Code

```bash
claude mcp add --transport http message-one https://app.messageone.in/mcp/messages
```

### ChatGPT

Settings, Apps and Connectors, turn on developer mode, then create a connector with the server URL above.

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "message-one": {
      "url": "https://app.messageone.in/mcp/messages"
    }
  }
}
```

## What your assistant can do

- Find contacts and segments, add tags and update fields
- Read inbox conversations and reply
- Draft, schedule and check WhatsApp broadcasts
- Create and update flows, automations and AI agents
- Pull analytics for broadcasts, flows and new contacts
- Search the full Message One API for anything not in the default tool list

Actions that send messages or change data ask for your confirmation first. Read actions do not.

## Example prompts

- "Find contacts tagged lead who wrote to us in the last 7 days."
- "Draft a WhatsApp broadcast with our Diwali offer for repeat buyers. Don't send it yet."
- "How many conversations are waiting for a reply right now?"
- "Show last week's broadcast stats."

## Links

- Product: https://messageone.in
- MCP page: https://messageone.in/mcp/
- Pricing: https://messageone.in/pricing/
- Support: support@messageone.in

## License

The files in this repository are MIT licensed. The Message One service has its own [terms](https://messageone.in/terms/).
