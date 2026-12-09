---
name: vidiq-idea-to-short
description: Take a creator from an idea to a narrated YouTube Short in one sitting, then offer to post it. Picks the angle from their channel, writes a hook-first script, makes the video voice-first, finishes it on the creator's yes, and packages it for upload. Use when asked 'make me a Short', 'turn this idea into a YouTube Short', 'make a video about [topic] for Shorts', 'make a narrated Short from my script', or 'make and post a Short'. Quote a new idea from this chat before starting even the preview. For Shorts ideas alone use vidiq-shorts-inspiration or vidiq-video-ideas; for a script without a video use vidiq-packaging-studio.
---

# vidIQ Idea to Short

Make one narrated, vertical Short with `vidiq_generate_video` and carry it to a post. The tool
plans the scenes, their lengths, and the cut; you bring the angle, the script, and the creator's
approvals. If `vidiq_generate_video` is not listed, or its listed schema has no `narration` and
`voiceover` fields, deliver the script and the package, and say that a narrated video needs a
vidIQ connection whose video tool takes them.

## Start from what works

Reuse the idea, channel, and evidence already in the conversation, including results from
`vidiq-video-ideas`, `vidiq-shorts-inspiration`, or `vidiq-next-video-planner`; never rerun their
research. With no idea yet, call `vidiq_user_channels`, then `vidiq_channel_videos` with
`videoFormat: "short"` and `popular: true` for the chosen channel, and `vidiq_youtube_video_idea`
with `videoFormat: "short"`. For a deeper scan, run one of those skills and return with its pick.

## Settle the angle only for an open request

When the creator names a concrete topic or supplies a script, skip this step and ask nothing:
write the script and start the video in the same turn. For an open request ("make me a Short for
my channel"), start with the angle the channel's data supports best, and name the two or three
other angles in the reply. Only when the data points to no clear pick, offer two or three angles
in one message, each a one-line hook and payoff, with your pick, and ask anything else that
changes the script, such as its language. Never ask for scene counts, shot or video lengths, a
model, or a resolution: the tool decides them.

## Write the script

The script is exactly what the narrator says, in the audience's language: about 35 words (30 to
40), about five breaths, a video of about 20 seconds, unless the creator or the pitch gives a
length (then at most 2 words a second of it). Write natural sentences of varied length, the way a
good narrator speaks. The tool voices the script first and changes the picture at each sentence end, and at a
comma, semicolon, colon, or dash where the voice pauses with at least 6 words on each side of it.
So write in breaths of 6 to 9 words, each naming something to show: a sentence is one breath, or
two or three joined by commas. A comma after fewer than 6 words does not change the picture, so
such a sentence counts as one breath and stays within 9 words. The hook is the first sentence: one
breath of at most 7 words with no comma (the payoff, stakes, or surprise, no greeting), because it
is the first shot and the preview. The payoff is the last breath. No lists of bare noun phrases.
Add one ask (subscribe, comment, or follow) only when the creator asked for one or named a goal
that needs it; never more than one. Every word is read aloud: no stage directions, speaker labels,
emojis, or hashtags, and numbers and names written as they are said.
Measure the final words once with `vidiq_before_stating_script_length`. Worked examples, if
wanted, are in [Script guide](references/script-guide.md).

Use a script the creator supplies word for word and start with it at once. If its hook is weak,
offer one stronger opening line in the reply to the start, as an optional change; never hold the
video for it.

For a Short based on a new idea proposed in this chat, or when asked for a price, set
`quoteOnly: true`, show the quote, and start only after approval. When directly asked to make a
Short from an idea or script supplied by the creator, the tool starts a priced first part and
holds any rest for their yes. Do not call the video tool for ideas or scripts alone.

## Make it voice-first

In the same turn as the script, call `vidiq_generate_video` once with:

- `prompt`: the creator's request and the look. Specify the opening shot that proves the hook and
  the last shot that shows its payoff. Graphics use only numbers the script supports, and nobody
  speaks on screen under narration. Keep words to be heard in `narration`.
- `narration`: the script, character for character;
- `voiceover: "on"` and `aspectRatio: "9:16"`.

Pass `duration` when the user, pitch, or script states a running time. Do not pitch a version the
tool cannot make. Leave out `scenes`, `model`, `resolution`, and `startWhole` unless asked.
Keep the returned `videoId` and follow the result's `message`. When its `videoStatus` is
`confirm` or `plan_needed`, nothing started or was charged: relay its question or next step.

## What started, then the rest

Read what started from the result's `message`, never from a `planId` alone. It says one of three:

- **A preview started, the rest held.** Where the result says a card shows the video, do not
  poll: reply at once with the script being voiced, what started, what it charged, and what the
  rest costs, in the result's words (credits only as the result states them), and that the card
  shows the preview when it is ready, with the button for the rest; ask no separate question.
  Where it says this chat shows no card, poll `vidiq_job_poll` with the `videoId` until the
  preview is ready, then say the same with its link exactly as returned.
- **Part started, the rest held, no preview** ("Held, not charged"). Reply at once with the
  script being voiced, what started, what it charged, and what the rest costs, in the result's
  words, and ask for the yes to the rest. Promise no preview or button, and poll for none.
- **Everything started.** No second yes comes: package it in the reply to that start, as below.

On a yes to the rest, call `vidiq_generate_video` with the result's `planId` alone; never resend
a call because it is slow. Changes to the script or the look come after the start.

Package in one reply, to the full video's start or to the yes: what started and what it charged,
in the result's words; a title with the payoff in its first words (`vidiq_generate_titles` with
`type: "short"` helps); a two-line description with the topic's search phrase; and one offer to
post, through the card's Post button once the video is ready, or on the creator's word. Where a
card shows progress, do not poll or wait for the finished link. In a chat with no card, poll until
the result gives the link and include it. Never promise to come back later: you speak only when
the creator writes.

The finished video is put together by itself: never call `vidiq_compose` for it. A change after
the start goes to one scene: `videoId`, `scene`, and a `prompt` saying only what to change,
charged as a clip. A scene refused by content rules needs a new description from the creator,
never the same words. When credits fall short, offer only what the result offers. More cases are
in [Troubleshooting](references/troubleshooting.md). Changes to a scene, the voice, captions, or
music stay on this video through `videoId`; for a cut of the finished file, or frame-exact notes in
a review player, hand over to `vidiq-video-editing`.

## Post on the creator's word

Follow `vidiq-publishing`. First settle where it goes: `vidiq_social_account_list` for YouTube;
with several channels, ask which and use its exact `platformAccountId`; in the same question
confirm the title and ask the privacy. Then read the finished `videoUrl` with `vidiq_job_poll` and
the `videoId`, import it with `vidiq_video_upload` exactly as returned, and wait for its
`uploadId`. Only then call `vidiq_social_post_draft_create` with `text` set to the description (on
YouTube, `text` is the description), that `uploadId` as the video in `media`, and a YouTube
destination carrying the account, title, and privacy; show the draft and publish only on approval.
Call it posted only once `vidiq_social_post_status` shows the destination completed, with its
link. A card's Post button posts the title alone, without the description: when the creator wants
the description on the video, post from the chat as above.

## Do not

- Ask permission to get a quote, or hold the video for a hook suggestion.
- Ask for scene counts, lengths, seconds, a model, or a resolution.
- Paraphrase, trim, or polish the script or a supplied one in `narration`, or put spoken words in
  `prompt`.
- End the script on an ask the creator did not want, or put more than one ask in it.
- Suggest or add a motion graphic, intro, or title card the creator did not ask for.
- Leave out `voiceover`: state `off_user_declined` only when the creator refuses a voice, and
  `off_not_suited` for a visuals-only video, which this workflow does not make.
- Quote a price, length, voice, button, or result the tool did not state.
- Re-plan, rewrite, or start another video after the start unless the creator asks; never
  resend a call because it is slow.
- Promise to come back later, or to send the link when the video is ready.
- Publish or schedule anything the creator has not approved as a draft.
