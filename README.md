# Seamless Messaging for Claude

Use your [Seamless Messaging](https://seamless-messaging.eu) Inbox from Claude: list and search WhatsApp, Telegram and SMS conversations with the Inbox filters and your saved views, open the photos, documents and voice notes customers send, read the Pipedrive context, reports and logs, see where you were mentioned or what was assigned to you, work through your team's queue and hand conversations to a team, block senders who should not reach your team, keep notes, labels and templates tidy (with template categories and files), set up automation rules such as away messages, follow-up sequences and business hours, start or stop a follow-up for a conversation, and draft replies that you approve before they are sent.

## What's inside

| Part | What it does |
|---|---|
| MCP server | Connects Claude to `https://seamless-messaging.eu/mcp` with OAuth. You sign in with your Seamless account and choose which workspaces Claude may use. |
| `messaging-basics` skill | Rules Claude follows: workspace and sender selection, and draft → show → confirm → send. |
| `reply-to-customer` skill | Finds the conversation, reads history and CRM context, and drafts a reply in the customer's language. |
| `customer-brief` skill | Read-only summary of a customer before a call: deal, recent messages, open items, next step. |
| `automation-rules` skill | For owners and admins: reads, creates and changes automation rules (follow-up sequences and conditions on message, contact, conversation, time and Pipedrive fields included) and business hours, always previewed and confirmed; new rules start switched off. Any member can start or stop a follow-up sequence in a conversation they work on, also previewed and confirmed. |

Supported channels: WhatsApp, Telegram and SMS (Twilio).

## Install

Full step-by-step guide: [Connect Claude](https://seamless-messaging.eu/docs/en/claude) ([en español](https://seamless-messaging.eu/docs/es/claude)).

### Claude Code

Run these in Claude Code:

```
/plugin marketplace add seamless-messaging/claude-plugin
/plugin install seamless-messaging@seamless-messaging
```

Then run `/mcp`, choose `seamless-messaging` and select **Authenticate**. A browser window opens. Sign in to Seamless Messaging and select the workspaces Claude may use.

### Claude apps (web, desktop, mobile)

Add a custom connector in **Settings → Connectors** with this URL:

```
https://seamless-messaging.eu/mcp
```

Custom connectors require a paid Claude plan. On Team and Enterprise plans, an owner may need to add the connector first.

## How sending works

Claude never sends on its own. It creates a **draft**, which also appears in your team's Seamless Inbox, shows you the recipient, channel, sending number and text (and the follow-up sequence, if you asked for one), and sends only after you say yes to that exact text. Editing a draft invalidates earlier approvals.

## Security and privacy

- Sign-in uses OAuth 2.1 with PKCE. Claude never sees your password, API keys or channel credentials.
- Claude sees only the workspaces you select and the conversations your role allows in the Inbox.
- Read access (`mcp:read`) and draft/send access (`mcp:write`) are separate scopes.
- You can remove access at any time by disconnecting the connector in Claude.

Privacy policy: https://seamless-messaging.eu/en/legal/privacy

## Requirements

- A Seamless Messaging account with access to at least one workspace.
- Claude Code, or a Claude plan that supports custom connectors.

## Support

- Documentation: https://seamless-messaging.eu/docs/en/claude
- Website: https://seamless-messaging.eu
