---
description: Status of every brand conversation — who's waiting, what tier, what's next.
argument-hint: "[brand] [stale|all]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_read_thread, mcp__Slack__slack_search_public_and_private, mcp__Slack__slack_send_message_draft, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Scope: $ARGUMENTS — a specific brand, or the whole pipeline. Default: whole pipeline.

## Build the pipeline

Read `partners`. Reconstruct every live brand conversation into these stages:

`inbound` → `scoped` → `quoted` → `verbal` → `signed` → `shooting` → `delivered`

Map each thread to the tier it's actually discussing (Location Partner, Wardrobe + Prop,
Themed Episode, Series Presenting Sponsor, Brand Residency). If a thread hasn't landed on
a tier yet, mark it `untiered` — that's usually the real reason it's stalled.

## Output

```
PARTNER PIPELINE · <date>

<STAGE>
  <Brand> · <tier> · last touch <n>d ago
    next: <the specific next action and whose it is>
```

Then two closers:

**Waiting on us** — every thread where the last message is theirs. Sorted oldest first.
This is the only list that matters and it goes at the bottom where it's seen last.

**Founding window** — days remaining until December 31, 2026, and how many deals are
still unsigned. Only include this while the window is open.

## Rules

- Rates and deal values stay in this output and in the `partners` channel. If the user
  asks to post this anywhere else, strip the numbers first and say that you did.
- A brand that has gone quiet for 14+ days is `stale`, not `active`. Say it plainly —
  an honest pipeline is the point.
- Never draft outreach to a brand from this command. It reports; it doesn't sell.
  If the user wants a follow-up written, do it as a separate, deliberate step.
