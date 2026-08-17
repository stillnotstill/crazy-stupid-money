---
description: Build the CSM production standup — shoots up next, cuts in flight, drops scheduled, partners waiting.
argument-hint: "[post|draft]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_read_thread, mcp__Slack__slack_send_message_draft, mcp__Slack__slack_send_message, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

This is a production standup, not an engineering one. Four questions, in this order.

1. **Where's the camera going?** Read `shoots`. Upcoming shoot days, locations,
   anything that needs a permit, a release, or a person confirmed.
2. **What's in the edit?** Read `post`. Every clip and cut in flight with its state.
   Flag anything that has sat in one state more than three days.
3. **What drops next?** Read `posting`. The next 3–4 posts against the target cadence
   (3–4/week, Money Clips every other day, Extended Cut weekly). Say plainly if the
   schedule is short — running dry is the failure mode this standup exists to catch.
4. **Who's waiting on us?** Read `partners`. Any brand thread with no reply from CSM.
   Names and status only — no rates in a standup.

## Output

```
CSM standup · <date>

SHOOTS      <next shoot day, location, what's unconfirmed>
EDIT        <n> in flight · stuck: <clip, days>
DROPS       <next drop, platform, date> · <n> scheduled vs <n> needed this week
PARTNERS    <n> awaiting reply · oldest: <brand>, <days>
```

Under it, a short **Today** list — at most three things, each one an action with an owner.

Default is to show the user the draft only. `post` in $ARGUMENTS means draft it into
the `general` channel with `slack_send_message_draft` and ask before sending.
