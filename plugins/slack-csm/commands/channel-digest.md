---
description: Digest the CSM production channels — what got decided, what's blocked, what's waiting on you.
argument-hint: "[channel or 'all'] [since: today|2d|week]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_read_thread, mcp__Slack__slack_search_public_and_private, mcp__Slack__slack_read_user_profile, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Arguments: $ARGUMENTS — a channel name or role, or `all`. Default: `all`, last 2 days.

## Do this

1. Resolve the target channels. `all` means the production spine in this order:
   `shoots` → `post` → `posting` → `partners` → `metrics`. Skip any that don't exist
   in the workspace rather than erroring.
2. Read each channel over the window. Pull threads too — the decisions usually live
   in replies, not in the parent message.
3. Collapse each channel into at most **five lines**. If a channel has nothing that
   needs a human, write one line saying so.

## Output

```
CSM · <window>

SHOOTS
  · <fact>. <owner>, <date>. [thread]
BLOCKED
  · <what is stuck> — waiting on <who>
NEEDS YOU
  · <question nobody answered> — <channel>, <how long it has sat>
```

Order sections by urgency, not by channel. `NEEDS YOU` is the point of the digest —
if it's empty, say `Nothing waiting on you.` and stop.

Rules that matter here:

- A thread with an unanswered question outranks a thread that resolved itself.
- Attribute by first name. Link permalinks, don't quote paragraphs.
- Keep partner rates out of this digest unless the user asked for `partners` by name.
- Do not send this to Slack. It's for the person who ran the command. If they want it
  posted, draft it with `slack_send_message_draft` and let them approve.
