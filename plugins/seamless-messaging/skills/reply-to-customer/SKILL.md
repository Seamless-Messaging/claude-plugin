---
name: reply-to-customer
description: Draft a reply to a customer's WhatsApp, Telegram, SMS, Instagram or Messenger message, or answer their comment on an Instagram or Facebook post, using the conversation history and Pipedrive context, then send it only after the user approves. Use when the user says things like "reply to Anna", "answer the last message from Acme", "what should I tell this client", "draft a follow-up to the WhatsApp from yesterday", "reply to Anna's comment under our post".
argument-hint: "[customer name, company or phone number] [what the reply should say]"
---

# Reply to a customer

Follow the rules in the `messaging-basics` skill, especially the draft-confirm-send flow.

1. **Find the conversation.** Search for the customer the user named:
   - `find_contacts` for a name, company or phone number;
   - `search_conversations` for words from the message.

   If several conversations match, show a short list (name, channel, workspace, last message date) and ask which one. Do not pick for the user.
2. **Read the context.**
   - `get_conversation` for the recent messages.
   - `get_crm_context` for the Pipedrive deal, stage, owner and notes.
   - If the thread is long or refers to earlier messages, use `get_contact_timeline` (page back with `nextBefore`).
   - If the customer sent a file, photo or voice note you need to answer, open it with `get_attachment`.
   - On Instagram and Messenger, `origin` says what started the conversation (an ad, a link, a comment, a conversation starter) and `comments` lists the person's comments on your posts; use them to understand what the person is asking about.
3. **Work out what needs answering.** Summarise the customer's last message(s) in one or two lines, plus anything still open (questions not answered, promised follow-ups).
4. **Write the reply.**
   - Use the customer's language and the tone of the thread. Take the language from their written messages, not from a voice note's transcript, which can be a translation. If they only sent voice notes, ask the user which language to use.
   - Use what the user asked you to say. Fill in facts only from the conversation or CRM.
   - Ask the user rather than inventing a missing fact: a price, a date, an availability, a status.
5. **Instagram and Messenger: check the 24 hours.** On these channels you can only reply, and only within 24 hours of the contact's last message (see `messaging-basics`). If the contact last wrote more than 24 hours ago, tell the user first that the reply cannot be sent until the contact writes again; offer to leave it as a draft in the Inbox. If `send_draft` later fails for this reason, say so plainly and do not retry.
6. **Create a draft** with `create_draft` and the `conversationKey`, so it goes back on the same channel and thread. If more than one sender could apply, check `list_senders` first. If the user wants a file sent with it, add it with `attach_file_to_draft`.
7. **Follow up if no reply (optional).** When the user wants an automatic follow-up if the customer does not answer, set `followUpRuleId` on the draft (`create_draft` or `update_draft`; `null` removes it). It must be a switched-on follow-up sequence that is offered when the sender chooses it and that allows the Send API source, because a draft sent through Claude counts as an API message; otherwise the draft call returns `follow_up_rule_unavailable`. Ask an owner or admin, or check the rule with `list_automation_rules` if you have that access. Never add a follow-up the user did not ask for.
   - **Written from a template:** pass the template's id as `templateId` on `create_draft` when the text comes from `render_template`. If a follow-up sequence is attached to that template, the draft gets it by default and shows it as `followUp`; tell the user. If they do not want it, set `followUp: false` (or `followUpRuleId: null`), and show the draft again.
8. **Show the draft**: recipient, channel, sending number or account, the full text, any attached file and, when set, the follow-up (`followUp.name` and its `summary`: what it sends and when, and that it stops when they reply). Ask whether to send, change it, or leave it as a draft in the Inbox.
9. **Answering a comment instead.** When the user wants to answer a comment rather than a message, use `reply_to_comment` as described in `messaging-basics` ("Replying to a comment"): public or private, the first call only previews, send only with the `confirmationToken` after an explicit yes.
10. **On an explicit yes**, call `send_draft` with the latest `confirmationToken` and report the result. On changes, `update_draft` and show it again: every edit, the follow-up included, changes the token.
