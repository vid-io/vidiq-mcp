---
name: vidiq-channel-playbook
description: Study a public YouTube channel's repeatable playbook, covering winning formats, hits versus typical uploads, underused breakout premises, audience anchors, and opening hooks. Use when asked 'study how [channel] works', 'what formats work for [channel]', 'channel content playbook', or 'analyze [channel]'s content strategy'. Health audits use vidiq_youtube_channel_audit; competitor lists, vidiq-competitor-watchlist; one video, vidiq-video-breakdown.
---

# vidIQ Channel Playbook

Read [Live surface notes](references/live-surface-notes.md) first, even when using only supplied evidence.

Describe what a public YouTube channel does repeatedly and well, so a creator can learn from it and
adapt the principles in original work. Any public channel qualifies, including the creator's own.
This workflow reads public evidence only and never private analytics.

## Stay in scope

- A channel health review, such as "audit my channel", "how is my channel doing", "why are my
  views low", or a 30-, 60-, or 90-day review, belongs to the hosted `vidiq_youtube_channel_audit`
  tool, not this workflow.
- Finding or managing the tracked competitor list belongs to `vidiq-competitor-watchlist`.
- A deep dive on one video belongs to `vidiq-video-breakdown`.

## Sample the channel

1. Resolve the channel from the supplied URL, handle, or name with `vidiq_channel_search`
   (`handle` for an exact handle, otherwise `query`), or `vidiq_user_channels` for the creator's
   own. Verify the returned `channelId`; ask when several channels match.
2. Use a bounded plan: one hits sample and one typical sample per format the request covers.
   `vidiq_channel_videos` requires `videoFormat` (`long`, `short`, or `live`); set `popular`
   explicitly (`true` for top performers, `false` for recent uploads). Both are bounded samples,
   never the full catalog, so every finding applies to the sampled videos only.
3. Add `vidiq_outliers` with the channel in `channelIds` when channel-relative breakouts matter
   for long-form or Shorts. Pass `contentType` (`long` or `short`) and a supported `language`
   explicitly; outliers has no live-only lane and rejects non-English Shorts. For live-only
   requests, skip outlier discovery, disclose unsupported coverage, and continue with the live
   catalog sample.
4. Use `vidiq_channel_stats` only when size or growth context changes the reading.

## Read the playbook

Read [Discovery evidence](references/discovery-evidence.md) before claiming a recurring pattern.

- **Format clusters:** group sampled videos by repeatable format (premise shape, length, series,
  production style) and note which clusters hold most of the hits.
- **Hits versus typical uploads:** compare each standout with typical uploads of the same format
  and comparable age. Older videos accumulate views, so normalize publication dates before
  comparing; without a comparable cohort, leave the comparison unavailable.
- **Underused breakout premises:** flag premises that overperformed in the sample but appear only
  once or twice. An unseen follow-up may sit outside the sample; say so.
- **Audience anchors:** list recurring topics, concepts, or framing cues in titles and openings
  that signal the intended viewer. Do not infer demographics or sensitive traits.
- **Signature strengths:** name what the creator does distinctively well, such as access,
  expertise, on-camera delivery, or editing craft, and label it as interpretation.
- **Opening hooks:** read `vidiq_video_transcript` for a few hits and a few typical uploads and
  compare the first lines of `transcription`. Preserve timestamps only if returned. Captions
  cannot establish scene timing; when visual pacing matters for one video, hand it to
  `vidiq-video-breakdown`.
- **Packaging:** inspect actual thumbnails before any visual claim; `vidiq_get_images` can fetch
  them when thumbnail URLs cannot be inspected directly. Otherwise limit the claim to titles.

Everything observed here is a single-channel observation; label it that way. Call a pattern
recurring across channels only with three relevant examples from independent creators, for example
through `vidiq_similar_videos` with the live `matchOn` and `excludeSeedChannel: true` (inspect
`signalsUsed`, `signalsFailed`, and `matchedBy` before relying on matches). A strength tied to one
creator's fame, access, or budget is context, not a transferable mechanism.

## Deliver

Return the channel, the sampled formats and counts, the evidence date, and the playbook: format
clusters, hits versus typical uploads, underused premises, audience anchors, signature strengths,
and hook patterns. Separate observations from hypotheses, state confidence and the strongest
competing explanation, and finish with the principles worth adapting. Keep the tone respectful of
the creator studied, and keep adaptations original: transfer mechanisms, never titles, scripts,
thumbnails, or a creator's identity.

To turn the lessons into concepts use `vidiq-video-ideas`; to draft titles, thumbnails, or scripts
use `vidiq-packaging-studio`.
