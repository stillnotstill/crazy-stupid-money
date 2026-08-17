---
description: Find where something was discussed across CSM Slack — a shoot, a brand, a clip, a guest.
argument-hint: "<what you're looking for>"
allowed-tools: mcp__Slack__slack_search_public_and_private, mcp__Slack__slack_search_public, mcp__Slack__slack_search_channels, mcp__Slack__slack_read_thread, mcp__Slack__slack_read_user_profile, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Looking for: $ARGUMENTS

## Search properly

One query is not a search. Run several passes and merge:

1. **Literal** — the term as given.
2. **CSM vocabulary** — the same idea in house terms. A shoot might be logged as the
   location (`Shakedown`, `Hollywood Blvd`), the event (`Bitcoin 2026`), or the date.
   A clip might be the guest's story (`the couch guy`), never a title.
3. **Brand or partner** — check the tier names from the config; a deal often shows up
   as "residency" or "presenting" before the brand is named.
4. **Adjacent people** — if one person owns that area, search their messages directly.

Dedupe threads that surfaced more than once. Rank by whether the thread *concluded*,
not by recency.

## Output

For each distinct discussion, at most three lines:

```
#<channel> · <date> · <participants>
<what was actually said or decided>
[thread]
```

End with **Current state:** one sentence on where the thing stands now, or
`Never resolved.` if it just stopped. If nothing turned up, say which queries you ran
so the user can tell you the term you're missing.
