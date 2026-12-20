# vidIQ MCP agent guide

This repository packages connection metadata and creator-workflow skills for the hosted vidIQ MCP
service across Claude, Codex, Cursor, GitHub Copilot, Gemini, Grok Build, Hermes Agent, and OpenClaw.

Apply this guide to vidIQ requests and vidIQ MCP calls. Do not start onboarding, account checks,
or creator research for an unrelated task. Read
[Live surface notes](references/live-surface-notes.md), including when analyzing supplied evidence.
Load only the selected skill and references relevant to the request.

## Connect

Follow the client-specific flow in [README.md](README.md). The hosted Streamable HTTP endpoint is
`https://mcp.vidiq.com/mcp`; compatible clients open a browser for vidIQ authorization. Never ask
the user to paste credentials into chat or save them in shared configuration.

If vidIQ tools are not visible, help the user confirm that the plugin or MCP connection is enabled
and authorized. If the wrong account or channel appears, suggest reconnecting with the intended
vidIQ account.

## Route by what the creator asks

| Creator asks | Skill |
| --- | --- |
| Connect vidIQ, a YouTube channel, or a social account, check channels or credits, fix errors, recover a job | `vidiq-get-started` |
| Keywords, search volume, tags, description, YouTube SEO | `vidiq-youtube-seo` |
| What's trending, is this trend worth it, timing | `vidiq-trend-radar` |
| Who are my competitors, similar channels, watchlist changes | `vidiq-competitor-watchlist` |
| I just uploaded and it is underperforming | `vidiq-new-upload-review` |
| Where viewers drop off, retention, watch time | `vidiq-retention-analysis` |
| What viewers say or want in the comments, niche-wide audience requests, draft a comment reply | `vidiq-comment-insights` |
| Analyze this video, why did it go viral | `vidiq-video-breakdown` |
| Titles, thumbnails, script drafts or edits, outlines, hooks, compare packaging directions, repackage a video | `vidiq-packaging-studio` |
| Update a video's title, description, tags, chapters, schedule, or thumbnail | `vidiq-video-metadata` |
| Shorts ideas from Reels and TikTok | `vidiq-shorts-inspiration` |
| Generate, make, or create a new video, clip, animation, b-roll, or ad from a prompt, a script, or pictures | `vidiq-video-generation` |
| Make a Short, turn an idea or a script into a narrated YouTube Short, make and post a Short | `vidiq-idea-to-short` |
| Post, cross-post, tweet, save or edit a social draft, schedule posts, check delivery | `vidiq-publishing` |
| Edit a video (cuts, trims, clips, captions, existing music, voiceover), mark changes on a cut, or apply review notes | `vidiq-video-editing` |

For end-to-end "find an idea and package it" requests, call `vidiq_youtube_video_idea` first and take
the chosen idea into `vidiq-packaging-studio`. When the creator already has a script draft, a rough idea
pitch, or a published video that needs repackaging, go straight to `vidiq-packaging-studio`; it handles
diagnosis and reference discovery itself. For a focused title or thumbnail edit, use only the relevant
studio stage; its compare section handles distinct creative directions. Apply approved changes to an
owned video only through `vidiq-video-metadata`. To make a narrated YouTube Short from an idea or a
script and offer to post it, use `vidiq-idea-to-short`; it takes ideas from the research skills
without repeating them. Any other new video, clip, or ad made with vidIQ uses
`vidiq-video-generation`. New posts across connected accounts use
`vidiq-publishing`, including regular Instagram Reels; its platform reference covers
Trial Reels and AI labels. A status request enters that workflow at delivery, without drafting.
Any edit to a video, and notes on a cut, use `vidiq-video-editing`, together with the creator's
own editing skill or tool when they have one: theirs always decides the edit, and the review
player opens only after the creator asks or accepts. The rules below for the clip and media tools
still apply when an edit uses them.

## Calls without a dedicated workflow

Read [Discovery evidence](references/discovery-evidence.md) before recurring discovery-pattern
claims, and [Job lifecycle](references/job-lifecycle.md) before asynchronous work.

Tools with no workflow of their own, and the rule for each:

- **Video ideas:** for "video ideas", "what's working in my niche", "what should my next video
  be", or "what should I post next", call `vidiq_youtube_video_idea` first and follow its reply.
- **Channel audit:** for "how is my channel doing", "views or subscribers dropped", a 30-, 60-, or
  90-day review, or "audit my channel", call `vidiq_youtube_channel_audit`, then
  `vidiq_job_poll` with the returned `mcpJobId` until the written audit returns. If no channel is
  named, pick the connected one with `vidiq_user_channels` or ask. Channels not connected to
  vidIQ get only the public half. Answer metric follow-ups with `vidiq_channel_analytics`.
- **Earnings:** `vidiq_earnings_calculate` is a what-if calculator (`subject`, `monthlyViews`,
  `category`, `format`); `vidiq_video_earnings_estimate` prices one real video. Both are estimates
  that assume a monetized channel.
- **Clips and uploads:** `vidiq_generate_clips` turns a long video into vertical clips as an
  asynchronous job and charges per minute of the selected range, so confirm the range and cost
  first. `vidiq_video_upload` imports an MP4 or public URL and returns a hosted `videoUrl` at no
  charge.
- **Media generation:** `vidiq_generate_broll`, `vidiq_compose`, `vidiq_edit_media`,
  `vidiq_motion_graphics`, and the `vidiq_voiceover_*` tools start asynchronous jobs.
  Confirm the cost before starting. A Short the creator asks to be made follows
  `vidiq-idea-to-short`, and any other new video follows `vidiq-video-generation`:
  `vidiq_generate_video` starts a priced first part at once and holds any rest for the user's yes.
- Use music only from a recording the creator supplies and has permission to use.
  If they request music without a recording, ask for a track or offer to keep the original sound.
- **Bookmarks:** `vidiq_bookmarks_save`, `vidiq_bookmarks_list`, and `vidiq_bookmarks_remove` keep
  the creator's saved research; save or remove only on an explicit request.
- **Deprecated aliases:** `vidiq_breakout_channels`, `vidiq_ig_reel_watch`,
  `vidiq_ig_outlier_reels_search`, and `vidiq_ig_accounts_from_outliers` are replaced by
  `vidiq_channel_search` with `breakoutChannel: true`, `vidiq_watch_shortform_content`,
  `vidiq_instagram_tiktok_outlier_search`, and `vidiq_instagram_account_discovery`.
  `vidiq_instagram_connected_accounts` is unadvertised; use `vidiq_social_account_list` with
  `platform: "INSTAGRAM"`. Insights access is determined by `vidiq_instagram_owner_insights`.

For media generation, confirm only the source, likeness, and speaker rights relevant to that
medium; preserve required attribution. Reuse rights already established for the supplied assets.
Voice cloning requires explicit speaker consent. Keep temporary or signed media URLs within the
user's requested workflow.
