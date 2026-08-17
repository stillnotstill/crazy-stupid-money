# slack-csm

Crazy Stupid Money's customization of the Slack plugin.

The stock `slack-by-salesforce` plugin is a generic office assistant — standups about
tickets, digests about projects. CSM doesn't run on tickets. It runs on shoot days,
an edit queue, a posting calendar, and a partner pipeline. This plugin is the same
Slack tools pointed at that.

## Install

```
/plugin marketplace add /home/user/crazy-stupid-money
/plugin install slack-csm@crazy-stupid-corp
```

It uses the Slack MCP server from `slack-by-salesforce`, so keep that plugin enabled
and connected. This one supplies the commands, the voice, and the routing.

## Commands

Adapted from the stock plugin:

| Command | What changed |
| --- | --- |
| `/slack-csm:channel-digest` | Walks the production spine (shoots → post → posting → partners → metrics) and leads with what's waiting on you |
| `/slack-csm:summarize-channel` | Adds a pipeline view for `post`/`posting`; flags commercial terms in `partners` |
| `/slack-csm:find-discussions` | Searches in CSM vocabulary — locations, events, guest stories, tier names |
| `/slack-csm:standup` | Production standup: camera, edit, drops, partners. Catches a short posting week |
| `/slack-csm:draft-announcement` | House voice, hard length limits, verdict sign-off, holds anything naming an unsigned brand |

New, no stock equivalent:

| Command | What it does |
| --- | --- |
| `/slack-csm:shoot-recap` | Turns a shoot day into an edit queue. Treats unsigned releases as blockers |
| `/slack-csm:post-drop` | Announces a clip going live, after checking the calendar for cannibalization and cadence drift |
| `/slack-csm:partner-pipeline` | Every brand conversation by stage and tier, with "waiting on us" and the founding-partner countdown |

## Tuning it

Everything company-specific lives in [`config/workspace.md`](config/workspace.md) —
channel names, formats, platforms, partnership tiers, standing rules. Commands resolve
channels at runtime and fall back to asking, so a stale name degrades gracefully, but
that file is the place to make edits.

The channel names in there are proposed defaults, not read from a live workspace.
Replace them with your real ones on first use.

## Standing rules

Baked into every command:

- **Draft, don't send.** `slack_send_message_draft` by default; explicit approval to post.
  Scheduling counts as sending.
- **Guests by story, not by name.** Interviewees are members of the public.
- **Rates stay in `partners`.** Numbers don't travel to other channels.
- **Verdicts are reported, never invented.**
