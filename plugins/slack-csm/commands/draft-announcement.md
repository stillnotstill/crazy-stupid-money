---
description: Draft a CSM announcement in the house voice — new drop, partner signing, milestone, schedule change.
argument-hint: "<what you're announcing> [channel]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_send_message_draft, mcp__Slack__slack_schedule_message, mcp__Slack__slack_send_message, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Announcing: $ARGUMENTS

## Before writing

Search the target channel for the last few announcements and match their length and
shape. An announcement that reads differently from the ones around it reads as an ad.

Then pick the frame:

| Announcing | Frame |
| --- | --- |
| a drop going live | what the story is, where it's live, the verdict |
| a partner signing | tier, what we're shooting, when — no rate |
| a milestone | the number, then what it changes |
| a schedule change | what changed, what people should do differently |
| a roadmap phase | which phase (see config), what it unlocks |

## Write it

Three parts, hard limits:

1. **One line of what happened.** No preamble, no "excited to share."
2. **Two or three lines of what it means** — for the shoot schedule, the edit queue,
   or the posting calendar. Concrete.
3. **One line of what to do**, or nothing if there's nothing to do.

For a drop announcement, close with the verdict on its own line — `— money`. It's the
show's signature and it works internally too.

## Then

Produce the draft in chat first. On approval, place it with
`slack_send_message_draft` in the resolved channel — `announcements` unless the user
named one. Ask before it actually sends, every time, no exceptions for this command.

If the announcement names a brand that hasn't countersigned, say so and hold it.
