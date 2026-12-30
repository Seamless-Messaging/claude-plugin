# Seamless Messaging for Claude

Use your [Seamless Messaging](https://seamless-messaging.eu) Inbox from Claude: list and search WhatsApp, Telegram, SMS, Instagram and Messenger conversations with the Inbox filters and your saved views, open the photos, documents and voice notes customers send, see the calls in a conversation (answered or missed, and how long), see where an Instagram or Messenger conversation came from (ad, link, comment, conversation starter) and the person's comments on your posts, read the Pipedrive context, reports and logs, see where you were mentioned or what was assigned to you, work through your team's queue and hand conversations to a team, block senders who should not reach your team, keep notes, labels and templates tidy (with template categories and files), set up automation rules such as away messages, follow-up sequences and business hours, start or stop a follow-up for a conversation, and draft replies, also to comments, that you approve before they are sent.

## What's inside

| Part | What it does |
|---|---|
| MCP server | Connects Claude to `https://seamless-messaging.eu/mcp` with OAuth. You sign in with your Seamless account and choose which workspaces Claude may use. |
| `messaging-basics` skill | Rules Claude follows: workspace and sender selection, the Instagram and Messenger reply rules, comment replies, template buttons and account profile settings, linking a conversation to a Pipedrive person or creating a person or deal for it (previewed and confirmed), and draft → show → confirm → send. |
| `reply-to-customer` skill | Finds the conversation, reads history and CRM context, and drafts a reply in the customer's language. |
| `customer-brief` skill | Read-only summary of a customer before a call: deal, recent messages, open items, next step. |
| `automation-rules` skill | For owners and admins: reads, creates and changes automation rules (follow-up sequences, wait for a reply, questions with choices or a phone number, automatic replies to comments on Instagram and Facebook posts, and conditions on message, contact, conversation, time and Pipedrive fields included) and business hours, always previewed and confirmed; new rules start switched off. Any member can start or stop a follow-up sequence in a conversation they work on, also previewed and confirmed. |

Supported channels: WhatsApp, Telegram, SMS (Twilio), Instagram and Facebook Messenger. CRM: Pipedrive.

Calls: in workspaces that use calling, Claude can read the calls in a customer's history (answered or missed, duration, and a recording link when one is stored). Placing and answering calls happens in the app; Claude cannot make calls.

Voice notes: where voice messages are transcribed, Claude reads and searches them in your Seamless Messaging app language. The first time one is read in a new language, a conversation can still show it in the language spoken. Owners and admins can have the text sent to their own system by webhook (event `message.transcribed`), previewed and confirmed, and turned on in the app.

## Install

Full step-by-step guide: [Connect Claude](https://seamless-messaging.eu/docs/en/claude) ([en español](https://seamless-messaging.eu/docs/es/claude)).

### Claude Code

Run these in Claude Code:

```
/plugin marketplace add seamless-messaging/claude-plugin
/plugin install seamless-messaging@seamless-messaging
```

Then run `/mcp`, choose `seamless-messaging` and select **Authenticate**. A browser window opens. Sign in to Seamless Messaging, check the address access is sent to (`localhost`, this device) and select the workspaces Claude may use.

### Claude apps (web, desktop, mobile)

Add a custom connector in **Settings → Connectors** with this URL:

```
https://seamless-messaging.eu/mcp
```

Custom connectors require a paid Claude plan. On Team and Enterprise plans, an owner may need to add the connector first.

## How sending works

Claude never sends on its own. It creates a **draft**, which also appears in your team's Seamless Inbox, shows you the recipient, channel, sending number and text (and the follow-up sequence, if you asked for one), and sends only after you say yes to that exact text. Editing a draft invalidates earlier approvals.

## Instagram and Messenger

On Instagram and Facebook Messenger you can only reply to people who wrote to you:

- A contact must message your business account first. Claude never sends a first message to someone new on these channels; Instagram contacts are identified by their @username.
- You can reply for 24 hours after the contact's last message. After that, you can reply again as soon as the contact writes again.
- Some accounts may allow a person replying by hand in the app more time. That longer time never applies to replies sent through Claude.

If the 24 hours have passed, Claude tells you before drafting, and a send that comes too late is refused and nothing is sent. The draft stays in the Inbox, and you can send it once the contact writes again.

Claude can also reply to a comment on your posts, publicly under the comment or privately (one message per comment, within 7 days). It shows you the comment and the exact reply first and sends only after you confirm. Owners and admins who allowed workspace administration can change an account's conversation starters, menu and comment settings, also previewed and confirmed.

## Security and privacy

- Sign-in uses OAuth 2.1 with PKCE. Claude never sees your password, API keys or channel credentials.
- Claude sees only the workspaces you select and the conversations your role allows in the Inbox.
- Read access (`mcp:read`) and draft/send access (`mcp:write`) are separate scopes.
- The approval page shows the app's name and the address access is sent to. Approve only a connection you started yourself.
- You can remove access at any time by disconnecting the connector in Claude. Changing or resetting your Seamless Messaging password also ends it; connect again to continue.

Privacy policy: https://seamless-messaging.eu/en/legal/privacy

## Requirements

- A Seamless Messaging account with access to at least one workspace (Starter, Shared Inbox or Business). On Starter, the tools for teams, assignment, saved Inbox views, internal notes and team notifications are not available.
- Claude Code, or a Claude plan that supports custom connectors.

## Support

- Documentation: https://seamless-messaging.eu/docs/en/claude
- Website: https://seamless-messaging.eu
