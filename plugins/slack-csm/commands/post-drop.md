---
description: Announce a clip going live and set up the cross-platform push.
argument-hint: "<clip> [platforms] [when]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_send_message_draft, mcp__Slack__slack_schedule_message, mcp__Slack__slack_add_reaction, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Dropping: $ARGUMENTS

## Check the calendar first

Read `posting` before writing anything. Two things kill a drop:

- **Cannibalization** — another clip went live within 24h, or is scheduled to.
- **Cadence drift** — the week is short of the 3–4 post target, or two Money Clips are
  stacked on the same day when the format is every-other-day.

If either is true, say so and propose a slot before drafting the message.

## The drop message

```
LIVE · <the story in one line>
<verdict>

<platform> — <link>
<platform> — <link>

<one line of why this one might travel: the hook, the number, the reaction>
```

Default platforms for a Money Clip: Instagram, TikTok, YouTube Shorts, X.
Extended Cuts go to YouTube, with a clip cut-down pointing at it.
Use the handles from the config — get them exactly right, they get copy-pasted.

## Then

- Draft into `posting` with `slack_send_message_draft`.
- If the user gave a time, offer `slack_schedule_message` for that slot instead —
  and confirm before scheduling, since scheduling is sending.
- After it's up, offer to add a reaction to the original edit thread in `post` so the
  edit queue reflects that the clip shipped.

Don't write the caption for the platform itself here — that's the show's voice in
public, and it should be written deliberately, not as a side effect of a Slack post.
