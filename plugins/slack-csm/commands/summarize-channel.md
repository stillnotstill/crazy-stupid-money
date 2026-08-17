---
description: Summarize one CSM channel or thread, decisions first.
argument-hint: "<channel or thread link> [since: today|week|month]"
allowed-tools: mcp__Slack__slack_search_channels, mcp__Slack__slack_read_channel, mcp__Slack__slack_read_thread, mcp__Slack__slack_read_user_profile, mcp__Slack__slack_read_file, Read
---

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` and follow the `csm-slack-style` skill.

Target: $ARGUMENTS. If it's a Slack permalink, read that thread. If it's a channel name
or role, resolve it against the channel map and read the window (default: one week).

## Output

**Decisions** — what was settled, who owns it, by when.
**Open** — what is still a question, and who it's waiting on.
**Context** — anything a person joining the channel today would need. Two lines max.

Then one line of raw shape: `<n> messages · <n> threads · most active: <name>`.

If the channel is `post` or `posting`, add a **Pipeline** section listing every clip or
cut mentioned with its current state (shot / cut / colored / captioned / scheduled / live).
That's the state people actually want and it's never written down in one place.

If the channel is `partners`, keep rates and deal values in the summary — that channel
is where they belong — but flag at the top that the summary contains commercial terms
so the user doesn't paste it somewhere else.

Do not editorialize about whether a decision was good.
