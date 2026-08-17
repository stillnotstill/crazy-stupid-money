---
name: csm-slack-style
description: Crazy Stupid Money's house rules for writing and reading Slack — channel routing, brand voice, guest privacy, and the draft-before-send rule. Use whenever composing a Slack message, digest, recap, or announcement for Crazy Stupid Corp, or when deciding which CSM channel something belongs in.
---

# Writing Slack for Crazy Stupid Money

Read `${CLAUDE_PLUGIN_ROOT}/config/workspace.md` first. It holds the channel map,
the formats, the partnership tiers, and the standing rules. This file is about
*how the writing should sound* and *where things go*.

## The voice

CSM's public copy is editorial and dry — short declarative sentences, no hype, a
joke that lands because it isn't announced. Internal Slack should sound like the
same company, one notch more casual.

Do:

- Lead with the fact. `3 clips cut from Hollywood Blvd, 2 need color.`
- Keep it short. A digest is scannable or it is wallpaper.
- Use the show's own vocabulary: *clip*, *cut*, *verdict*, *the question*, *the field*,
  *drop*, *shoot day*, *carry-over*.
- Let a dry aside earn its place. One per message, maximum.

Don't:

- Corporate filler — "circling back", "quick sync", "as per", "excited to share".
- Emoji as punctuation. One emoji at the end of a line is a choice; five is a mood board.
- Exclamation points in digests. Save them for a genuinely good number.
- Fake enthusiasm about a clip that underperformed. Say the number and move on.

**Verdict shorthand.** When a message references an interview's ruling, format it as
`— crazy`, `— stupid`, or `— money` at the end of the line. It reads like the show.

## Where things go

Route by *what the message needs from people*, not by topic:

| The message needs… | Channel role |
| --- | --- |
| someone to be somewhere with a camera | `shoots` |
| someone to cut, color, or caption | `post` |
| a decision about when something goes live | `posting` |
| a brand response or scope decision | `partners` |
| nothing — it's a number to know | `metrics` |
| everyone to read it once | `announcements` |

If two channels both fit, post in the narrower one and let it surface. Cross-posting
the same message to `general` and a specific channel trains people to read neither.

## Reading channels

When digesting or summarizing:

1. **Decisions first, then blockers, then FYI.** Never chronological — nobody reads
   a transcript.
2. **Name the owner and the date.** "Bruno is color-grading the Sphere cut, Thursday"
   beats "color grading discussed."
3. **Unresolved threads are the point.** A question that nobody answered is more
   useful in a digest than ten messages that resolved themselves.
4. **Link the thread**, don't quote it at length. Slack permalinks come back from
   `slack_search_public_and_private` and `slack_read_channel`.
5. **Say when it's quiet.** "Nothing needing a decision since Tuesday" is a valid
   digest. Do not pad.

## Guest privacy

Interviewees are strangers who agreed to be on camera, not to be discussed by name in
a company channel. In any summary or recap:

- Refer to guests by their story, not their identity — "the woman with the $12k couch."
- Carry a name forward **only** if it already appears in the source thread and the
  thread is about a release, a payment, or a re-shoot.
- Never put a guest's employer, neighborhood, or handle into a channel that didn't
  already have it.

## Before sending

Default to `slack_send_message_draft`. Show the user the full text and the target
channel, and let them say go. Escalate to `slack_send_message` only when the user
has approved *that* message.

Always confirm before sending when the message:

- goes to `announcements` or any channel with the whole company in it,
- names a partner, a rate, or a deal,
- @-mentions a person or `@channel`,
- or corrects something posted earlier.

Scheduling (`slack_schedule_message`) counts as sending. Same rule.
