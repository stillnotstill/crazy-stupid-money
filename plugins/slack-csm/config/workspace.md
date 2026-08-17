# CSM workspace config

Edit this file to match how your Slack is actually set up. Every command in this
plugin reads it before touching Slack. Nothing else needs changing.

## Company

- **Entity:** Crazy Stupid Corp (est. 2026)
- **Show:** Crazy Stupid Money ("CSM")
- **Format:** man-on-the-street interview show, one opening question —
  *"What's the craziest, stupidest money you ever spent?"*
- **Verdict:** every interview ends with a ruling — **crazy**, **stupid**, or **money**
- **Host / Executive Producer:** Joshua Matthew Peters
- **Home base:** Los Angeles. Shoots on location — Hollywood Blvd, Bitcoin 2026
  (Las Vegas), Shakedown Street outside The Sphere, 2026 World Cup, retail, festivals.
- **Inbound:** letters@crazystupid.money (press, partnerships, pitches) ·
  josh@crazystupid.money (partner comms)

## Output formats

| Format | Spec | Cadence | Home |
| --- | --- | --- | --- |
| Money Clip | 1–3 min, vertical 9:16 | every other day | IG, TikTok, YT Shorts, X |
| Extended Cut | 5–25 min, horizontal 16:9 | weekly | YouTube |
| Spare Change | quarterly publication on money behavior | quarterly (Issue No. 01, Q3 2026) | web |

Target posting velocity: **3–4 posts / week across 5 platforms.**

## Platforms

- Instagram — `@crazystupidmoney`
- TikTok — `@crazystupid.money`
- YouTube — `@CrazyStupidMoney`
- X — `@CrazyStupidCorp`
- LinkedIn — Joshua Peters

## Channel map

Names below are the *defaults*. Commands resolve them at runtime with
`slack_search_channels` and fall back to asking you, so a mismatch is not fatal —
but fixing the names here makes every command faster and quieter.

| Role | Default channel | What lives there |
| --- | --- | --- |
| `general` | `#csm-general` | everything with no better home |
| `shoots` | `#csm-shoots` | locations, call sheets, permits, shoot-day logistics |
| `post` | `#csm-post` | footage handoff, cuts, review links, edit notes |
| `posting` | `#csm-posting` | publish calendar, captions, platform drops |
| `partners` | `#csm-partners` | sponsor and brand pipeline, scopes, deliverables |
| `metrics` | `#csm-metrics` | views, retention, comment signal |
| `spare-change` | `#csm-spare-change` | the quarterly |
| `announcements` | `#csm-announcements` | company-wide, low-volume |

## Roadmap phases

Useful context when summarizing or announcing — say which phase a thing belongs to.

- **Phase 1 · now** — Money Clips, high-velocity discovery across 5 platforms
- **Phase 2 · Fall 2026** — YouTube series: extended cuts, themed compilations
- **Phase 3 · 2027** — The CSM Podcast: sit-down interviews, audio + video
- **Phase 4 · 2027+** — CSM Live: live audience events, panel verdicts

## Partnership tiers

Referenced by `/slack-csm:partner-pipeline` and `/slack-csm:draft-announcement`.
Founding-partner window closes **December 31, 2026**.

1. **Location Partner** — we shoot at your location, 1 shoot day + 2–4 Money Clips
2. **Wardrobe + Prop Collaboration** — product placement across 3–5 episodes
3. **Themed Episode** — CSM-style shoot in your category, 2–4 clips
4. **Series Presenting Sponsor** — 6–10 clips + compilation, end-card, description credit
5. **Brand Residency** — dedicated shoot day + long-form + product carry-over across 3–5 episodes

## Standing rules

- **Never post to Slack without review.** Use `slack_send_message_draft` by default.
  `slack_send_message` only when the user says "send it" about that specific message.
- **Guest privacy.** Interviewees are members of the public. Do not put a guest's
  full name, handle, employer, or location in a channel unless it is already in the
  thread you are summarizing. "The guy on Shakedown Street" is enough.
- **Money numbers.** Partner rates, deal values, and revenue stay in `partners`.
  Never carry them into `general`, `posting`, or `announcements`.
- **Verdicts are the show's, not yours.** When summarizing an interview, report the
  verdict that was given. Do not invent one.
