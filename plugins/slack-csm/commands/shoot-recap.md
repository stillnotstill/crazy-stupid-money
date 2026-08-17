---
description: Turn a shoot day into a Slack recap — what got shot, what's usable, what goes to edit.
argument-hint: "<location or date> [notes]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_read_thread, mcp__Slack__slack_read_file, mcp__Slack__slack_create_canvas, mcp__Slack__slack_send_message_draft, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Shoot: $ARGUMENTS

A shoot day produces the only input the rest of the company runs on. This recap is what
turns a card of footage into an edit queue.

## Gather

Read the `shoots` channel around that date, plus any thread the user linked. If they
pasted raw notes into the command, use those as the spine and use Slack only to fill
gaps. Ask for the interview count if you can't find it — don't estimate it.

## Recap format

```
SHOOT · <location> · <date>

<n> interviews · <n> usable · <n> flagged

THE KEEPERS
  · <the story in one line> — <verdict>
  · <the story in one line> — <verdict>

FLAGGED
  · <what's wrong: audio, release not signed, unusable>

TO EDIT
  · <n> Money Clips · <n> for the Extended Cut
  · footage handoff: <where it is, who has it>

NEXT
  · <the one thing that has to happen for this shoot to become posts>
```

Rules:

- Guests by story, never by name. `the guy who bought a boat he can't dock` is the format.
- Report verdicts as they were given on camera. If a verdict wasn't called, write `— tbd`,
  don't guess one.
- **Releases are a blocker, not a footnote.** Any interview without a signed release goes
  in `FLAGGED` even if it's the best story of the day.

## Then

Draft it into the `post` channel with `slack_send_message_draft` — that's where the edit
queue lives. Offer to also drop a canvas in `shoots` for a multi-day shoot (Bitcoin,
World Cup, festival runs) where one message won't hold it all.
