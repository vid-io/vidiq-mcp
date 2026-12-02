---
name: vidiq-niche-research
description: Find and validate YouTube niches. Discovers emerging, small-channel, or faceless opportunities, adapts a proven format to a new topic or language, and rates up to three niches Enter, Enter with a twist, Pass, or Insufficient evidence. Use when asked 'find a niche', 'faceless channel ideas', 'is [niche] worth starting', or 'compare these niches'. Timely trends use vidiq-trend-radar; video ideas within a niche, vidiq-video-ideas; keyword volume, vidiq-youtube-seo.
---

# vidIQ Niche Research

Read [Live surface notes](references/live-surface-notes.md) first, even when using only supplied evidence.

Find or evaluate a YouTube niche from sampled public evidence. Keep this workflow read-only, and
keep every opportunity an original adaptation: transfer a mechanism, never a creator's titles,
scripts, thumbnails, or identity.

## Choose the mode

Read [Discovery evidence](references/discovery-evidence.md) before evaluating candidates, including
supplied examples.

- **Discover:** the creator wants emerging, small-channel, or faceless opportunities, or wants to
  carry a proven format into a new topic, audience, or language.
- **Validate:** the creator names one niche or a shortlist. Evaluate at most three; ask which
  three matter when given more.

Reuse supplied format, language, market, on-camera or faceless preference, and production limits;
ask only for gaps that change the search. Keep the plan bounded.

## Discover candidates

1. Search `vidiq_channel_search` with a semantic `query` and `breakoutChannel: true`. Narrow only
   with requested or justified filters, and disclose them: `faceless`, `channelType` (`long`,
   `short`, or `mixed`), `languages` with `exactLanguage`, `avgViewsMin`/`avgViewsMax`, and
   `subscriberCountMin`/`subscriberCountMax`. `country` is the channel's base country, not audience
   geography. `publishedAfter` filters channel creation date, not first upload.
2. Search `vidiq_outliers` with a niche `keyword`, explicit `contentType` and `language`,
   `maxSubscribers` for the smaller-channel cohort, a recent `publishedWithin`, and
   `sort: breakoutScore`. Use `requireAllTitleTerms: false` for semantic discovery. Outliers
   rejects non-English Shorts; for non-English outliers, `all` narrows to long-form and discovery
   is capped at six months. Disclose unsupported coverage.
3. To adapt a proven format, name its mechanism (promise, structure, production model) apart from
   its topic, then run the same two searches on the target topic, audience, or language.
4. Group results into candidate niches by shared viewer motivation. Keep candidates backed by
   three relevant independent channels, then check openness with the validation lenses below.

## Validate a niche

Run each lens once per niche with the same filters across a shortlist, so niches stay comparable.

- **Sampled demand:** scoped `vidiq_outliers` shows whether recent overperformers come from
  several independent channels. Exclude one-off news, drama, and launch spikes.
- **Accessibility:** `vidiq_channel_search` with `breakoutChannel: true` and a disclosed
  `subscriberCountMax` or `publishedAfter` (channel creation date, not first upload) shows
  whether newer or smaller channels appear at all. `breakoutChannel` is a directional signal from
  a returned sample, not a population rate; never state a share of new channels that succeed. Tiny
  baselines make growth ratios unreliable.
- **Search demand:** `vidiq_keyword_research` with `mode: "research"` and one seed `keyword` per
  niche. Report volume and competition as returned; low search demand does not rule out a
  browse-driven niche, and search demand alone does not prove format fit.
- **Earnings scenario (optional):** `vidiq_earnings_calculate` models one month of `monthlyViews`
  in a `category`, with optional `country`, `language`, and `subscriberCount`.
  `subject: "video"` requires `format`; `subject: "channel"` omits `format` and uses
  `shortsShare`. Label the result a what-if estimate that assumes a monetized channel.
  `estimatedEarningsMin`/`estimatedEarningsMax` only filter the channel search and drop channels
  with unknown earnings; never present them as measured niche income.

## Decide

Show the raw evidence first, then the rubric judgment for each lens, clearly separated. The
verdict is an editorial judgment, not a performance prediction.

| Verdict | When it applies |
| --- | --- |
| **Enter** | Independent sampled demand, newer or smaller channels among the examples, and no contradicting evidence the creator cannot work around. |
| **Enter with a twist** | Demand is evidenced, but the direct lane is crowded or mismatched with the creator's limits. Name the original angle, format, audience, or language that changes the position. |
| **Pass** | Corroborated evidence contradicts the opportunity: demand came from a faded spike, is blocked by clear saturation without a viable angle, or needs resources the creator lacks. |
| **Insufficient evidence** | Fewer than three relevant independent examples after one bounded correction, or unsupported coverage. Assign sparse results here unless separate corroborated evidence establishes a reason to pass; name the read that would settle it. |

## Deliver

For each niche return the verdict, the evidence with actual filters, sample sizes, and date, the
per-lens rubric judgments, the strongest counterevidence, confidence, and what would change the
verdict. For Enter verdicts add a few original starting directions.

For short-lived or timely trends use `vidiq-trend-radar`; for video ideas within a niche
use `vidiq-video-ideas`; for keyword volume and upload metadata use `vidiq-youtube-seo`. To study
one example channel in depth use `vidiq-channel-playbook`.
