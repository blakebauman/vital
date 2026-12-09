# Connectors

Vital's agents and skills work with files and the web out of the box. Connecting the tools below lets them do more — draft outreach, schedule, produce assets, and post updates — without leaving your session. Vital never sends email on your behalf: outreach is drafted for you to review and send.

## Recommended connectors

| Purpose | Tool | How Vital uses it |
| --- | --- | --- |
| Email & outreach | Gmail (Google Workspace) | Draft journalist pitches, partner outreach, and launch emails for you to review and send. |
| Scheduling | Google Calendar | Book launch milestones, embargo dates, and design-partner calls. |
| Docs & storage | Google Drive / Docs | Store and share positioning, plans, and press materials. |
| Team chat | Slack (opt-in, see below) | Post launch updates, plans, and reports to a channel. |
| Design production | Adobe Express + Adobe suite | Build on-brand launch assets from the design briefs. |

## Notes

- **Google Workspace** (Gmail, Calendar, Drive) connects through your Claude connector settings. Once enabled in this workspace, Vital's agents use it automatically.
- **Chat**: Vital deliberately ships **no MCP servers** — installing a go-to-market plugin should not add network endpoints to your session. To connect Slack yourself, install Slack's own plugin in Claude Code (`/plugin install slack`), which configures Slack's MCP server (`https://mcp.slack.com/mcp`) and signs you in with OAuth. In Claude Desktop, add Slack from **Customize → Connectors**. A Slack workspace admin must approve the integration first. See [Slack's setup guide](https://docs.slack.dev/ai/slack-mcp-server/connect-to-claude).

  If your team uses **Microsoft Teams** instead, add your Teams MCP server to your own `.mcp.json` or project settings.
- **Adobe**: Adobe Express and the Adobe apps are used by the `design` agent and `design-brief` skill. Vital produces build-ready specs and directions you execute in Express; no MCP connection is required.
- Nothing here is mandatory. Every skill degrades gracefully to working with files and the web when a connector is not present.
