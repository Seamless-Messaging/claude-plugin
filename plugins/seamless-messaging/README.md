# Seamless Messaging

Work with your [Seamless Messaging](https://seamless-messaging.eu) Inbox from Claude. Search WhatsApp, Telegram, SMS, Instagram and Messenger conversations, see the calls in a customer's history, open the photos, documents and voice notes customers send, read the Pipedrive context of a customer (with direct links to the person, organisation and deal), see where an Instagram or Messenger conversation came from and the person's comments on your posts, and prepare replies (also to comments) that you review before anything is sent.

## Install in Claude Code

```
/plugin marketplace add seamless-messaging/claude-plugin
/plugin install seamless-messaging@seamless-messaging
```

Then run `/mcp`, choose `seamless-messaging`, select **Authenticate** and sign in. After you change or reset your Seamless Messaging password, authenticate again.

## What it includes

- **Seamless Messaging MCP server** (`https://seamless-messaging.eu/mcp`). You sign in with your Seamless Messaging account (OAuth with PKCE) and choose which workspaces Claude may use. Claude sees only those workspaces and only the conversations your role allows in the Inbox.
- **`messaging-basics` skill**: how Claude picks the workspace and the sending number, the Instagram and Messenger reply rules, comment replies, template buttons and account profile settings, linking a conversation to a Pipedrive person or creating a person or deal for it (each previewed and confirmed), and the draft, review, confirm, send flow.
- **`reply-to-customer` skill**: finds the conversation, reads the history and CRM context, and drafts a reply in the customer's language.
- **`customer-brief` skill**: a read-only summary of a customer before a call, with the deal, recent messages, open items and a suggested next step.
- **`automation-rules` skill** (owners and admins): read, create, change, switch on or off and delete automation rules (away message, welcome, round robin, keyword to label, follow-up sequences, wait for a reply, ask a question with choices or a phone number, automatic replies to comments on your posts) and edit business hours. Every change is previewed and confirmed, and new rules start switched off. Any member can start or stop a follow-up sequence for a conversation, also previewed and confirmed.

## Voice notes

If your workspace transcribes voice messages, Claude reads and searches them in your Seamless Messaging app language. The first time a voice note is read in a new language, a conversation can still show it in the language spoken; opening that voice note waits a few seconds for the translation.

Owners and admins who allowed workspace administration can also have Claude set up a webhook that sends the text of voice messages once it is ready (event `message.transcribed`). The change is previewed and confirmed, and a new webhook starts paused until you turn it on in the app.

## How sending works

Claude never sends on its own. It creates a draft, which also appears in your team's Inbox, shows you the recipient, channel, sending number and text (and the follow-up sequence, if you asked for one), and sends only after you approve that exact text. Editing a draft invalidates earlier approvals.

## Instagram and Messenger

On Instagram and Facebook Messenger you can only reply to people who wrote to you:

- A contact must message your business account first. Claude never sends a first message to someone new on these channels; Instagram contacts are identified by their @username.
- You can reply for 24 hours after the contact's last message. After that, you can reply again as soon as the contact writes again.
- Some accounts may allow a person replying by hand in the app more time. That longer time never applies to replies sent through Claude.

If the 24 hours have passed, Claude tells you before drafting, and a send that comes too late is refused and nothing is sent. The draft stays in the Inbox, and you can send it once the contact writes again.

Claude can also reply to a comment on your posts, publicly under the comment or privately (one message per comment, within 7 days). It shows you the comment and the exact reply first and sends only after you confirm. Owners and admins who allowed workspace administration can change an account's conversation starters, menu and comment settings, also previewed and confirmed.

## Data

The plugin contains only instructions and the server address. It runs no local code and sends data to no service other than the Seamless Messaging server above. Message content is read from and written to your Seamless Messaging workspaces through that server. Privacy policy: https://seamless-messaging.eu/en/legal/privacy

## Requirements

A Seamless Messaging account with access to at least one workspace (Starter, Shared Inbox or Business). On Starter, the tools for teams, assignment, saved Inbox views, internal notes and team notifications are not available. Supported channels: WhatsApp, Telegram, SMS (Twilio), Instagram and Facebook Messenger; CRM: Pipedrive. Calls made or received in the app can be read in a conversation's history; Claude cannot place calls.

## Documentation and support

- Setup guide: https://seamless-messaging.eu/docs/en/claude
- Support: https://seamless-messaging.eu
