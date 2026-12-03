---
name: vidiq-idea-to-short
description: Take a creator from an idea to a narrated YouTube Short in one sitting, then offer to post it. Picks the angle from their channel, writes a hook-first script, makes the video voice-first, finishes it after the preview, and packages it for upload. Use when asked 'make me a Short', 'turn this idea into a YouTube Short', 'make a video about [topic] for Shorts', 'make a narrated Short from my script', or 'make and post a Short'. Spends credits only after approval. For Shorts ideas alone use vidiq-shorts-inspiration or vidiq-video-ideas; for a script without a video use vidiq-packaging-studio.
---

# vidIQ Idea to Short

Read [Live surface notes](references/live-surface-notes.md) first, even when using only supplied evidence.

Make one narrated, vertical Short with `vidiq_generate_video` and carry it to a post. The tool
plans the scenes, their lengths, and the cut; you bring the angle, the script, and the creator's
approvals. If `vidiq_generate_video` is not listed, deliver the script and the package, and say
that making the video needs a vidIQ connection that lists the video tools.

## Start from what works

Reuse the idea, channel, and evidence already in the conversation, including results from
`vidiq-video-ideas`, `vidiq-shorts-inspiration`, or `vidiq-next-video-planner`; never rerun their
research. With no idea yet, call `vidiq_user_channels`, then `vidiq_channel_videos` with
`videoFormat: "short"` and `popular: true` for the chosen channel, and `vidiq_youtube_video_idea`
with `videoFormat: "short"`. For a deeper scan, run one of those skills and return with its pick.

## Settle the angle

Ask two questions at most before the preview. In one message, offer two or three angles, each a
one-line hook and payoff, recommend one, and ask anything else that changes the script: its
language if unclear, and whether the creator has their own script. Ask a second question only
when the answer leaves the angle open. Never ask for scene counts, shot or video lengths, a model,
or a resolution: the tool decides them.

## Write the script

Read [Script guide](references/script-guide.md). Call `vidiq_before_scripts_outlines_and_edits`
with the request verbatim and `task: "short"`, write the script, and measure it with
`vidiq_before_stating_script_length`. The script is exactly what the narrator says, about 60 to
110 words: the hook in the first line (no greeting), one idea per sentence of 5 to 14 words, each
naming something to show, and one ask at the end. End on Subscribe when the channel keeps making
Shorts like this one; ask for a comment when the topic invites an opinion; never stack asks.

Use a script the creator supplies word for word. If its hook is weak, suggest one change once;
keep their words unless they accept it.

Show the script and the look in one line (subject, setting, style), and ask for the go-ahead:
the preview spends credits, and its result gives the full video's price. That yes approves the
first call.

## Make it voice-first

Read [Job lifecycle](references/job-lifecycle.md). Call `vidiq_generate_video` once with:

- `prompt`: the creator's request and the agreed look, never words to be heard;
- `narration`: the approved script, character for character;
- `voiceover: "on"` and `aspectRatio: "9:16"`.

Leave out `duration`, `scenes`, `model`, `resolution`, and `startWhole` unless the creator asked
for them. The voice is made first and the picture is cut to it, so the script sets the length.
Keep the returned `videoId`, follow the result's `message`, and poll `vidiq_job_poll` with the
`videoId` when no card shows progress.

## Preview, then the full video

The start result means the preview is being made; call it ready only when the card or a later
`vidiq_job_poll` read says so. Then tell the creator in one line what the result says: what
started, what it charged, and what the rest costs. Where the card carries the button, ask no
separate question. On a yes in the chat, call `vidiq_generate_video` with the result's `planId`
alone. The finished video is put together
by itself: never call `vidiq_compose` for it. A change after the preview goes to one scene:
`videoId`, `scene`, and a `prompt` saying only what to change, charged as a clip. A scene refused
by content rules needs a new description from the creator, never the same words. When credits
fall short, offer only what the result offers. More cases are in
[Troubleshooting](references/troubleshooting.md).

## Package and offer to post

Give the creator the finished video's link from the result. Draft a title (`vidiq_generate_titles`
with `type: "short"` helps) with the payoff in its first words, and a two-line description with
the topic's search phrase. Offer once to post it. On a yes, follow `vidiq-publishing`:
`vidiq_video_upload` with the exact `videoUrl`, then `vidiq_social_post_draft_create` with a
YouTube destination; ask for the channel, title, and privacy, show the draft, and publish only on
approval. Call it posted only once `vidiq_social_post_status` shows the destination completed,
with its link. A card's Post button does the same.

## Do not

- Ask for scene counts, lengths, seconds, a model, or a resolution.
- Paraphrase, trim, or polish an approved or supplied script in `narration`, or put spoken words
  in `prompt`.
- Leave out `voiceover`: state `off_user_declined` only when the creator refuses a voice, and
  `off_not_suited` for a visuals-only video, which this workflow does not make.
- Quote a price, length, voice, button, or result the tool did not state.
- Re-plan, rewrite, or start another video after the preview unless the creator asks; never
  resend a call because it is slow.
- Publish or schedule anything the creator has not approved as a draft.
