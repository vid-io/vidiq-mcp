---
name: vidiq-video-generation
description: Use this skill before making any new video or animation when vidIQ is connected. It generates new footage from scratch from a prompt, a script or pictures; changing a video the user already has is vidiq-video-editing. An animation of a scene, character, creature or story is made as a generated video clip, and an explainer as narrated generated footage. Covers requests to generate, make or create a video, clip, explainer, intro, product video, promo, ad, trailer, b-roll, Short, Reel or TikTok like 'make a 20-second video about surfing in Santa Cruz'. vidIQ's models generate real footage in motion, with voiceover, captions and music. The user connected vidIQ for this; footage starts with a capped first part in vidIQ credits, and the rest waits for their yes. Not for a chart, diagram, GIF or slideshow from the user's data or text; an animation for a page or interface, such as a spinner or button; or a script with no video asked for. For a narrated YouTube Short for the creator's channel, use vidiq-idea-to-short.
---

# vidIQ Video Generation

Make the new video or animation the user asks for with `vidiq_generate_video`: generated footage
with voiceover, captions, and music. Once this skill is loaded for a video, an animated scene, or
an explainer, `vidiq_generate_video` is how it is made; start it as described below. If that tool
is not available, say that vidIQ's video tool is not connected.

## Choose in one step

- Footage of real-looking or cinematic things (people, places, animals, products, events, a
  story, an ad, a promo, a trailer, b-roll), an animation of a scene, character, or story (a
  rocket launch, a paper boat on a rainy street), or an explainer with visuals:
  `vidiq_generate_video`. This covers requests like "make a video about X" or "make an
  animation of X".
- A motion graphic the user asks for by name (an animated title card, kinetic text, a lower
  third, a stat or milestone card): `vidiq_motion_graphics`. It renders a layout you describe
  (`root`: text, numbers, icons, the user's image or logo, with animations) for
  `durationSeconds`, in 16:9, vertical, or square. It charges the whole render on submit, so in
  one message ask for any words it must show that the request lacks (a channel name) and confirm
  its cost in vidIQ credits, as its description states, before starting.
- No subject ("generate a video"): ask only what it should show, then start.
- Something drawn from the user's own data or text (a chart from numbers, a diagram, a GIF, a
  slideshow of their bullet points), or an animation for a page or interface asked for as such (a
  spinner, a button, a chart): not this skill.
- Trimming or editing a file the user supplied: `vidiq-video-editing`. A script with no video
  asked for: write it and make nothing. A narrated YouTube Short for their channel, from idea to
  post: `vidiq-idea-to-short`.

## Start it

The tool starts a priced first part and holds any rest for the user's yes, so the request
approves the first call: ask nothing before it. When the user asks for the price first, add
`quoteOnly: true`: nothing starts or is charged. Tell them the price, and on their yes do what the
quote's `message` says: call again with the chosen option's `planId` when it names one, otherwise
with the same arguments without `quoteOnly`. Call `vidiq_generate_video` once with:

- `prompt`: the user's request, whole, in their words; never words to be heard.
- `duration`: only when the user gave a length ("20 second video" is `20`).
- `aspectRatio`: only when the user said or implied a shape: `9:16` for a Short, Reel, TikTok, or
  vertical video; `16:9` for widescreen, landscape, or a regular YouTube video.
- `voiceover`: always. `"on"` when the user wants spoken words or the video carries a narrator (a
  story, an explainer, an ad); `"off_user_declined"` when they refuse a voice; `"off_not_suited"`
  for visuals alone, a music clip, or people talking on screen.
- `narration`: with `"on"`, always, so the server never writes the words. Use the user's own words
  character for character; otherwise write them yourself, for the ear: a hook in the first line,
  spoken to the viewer, saying what the pictures cannot (why, how, what it means), never what is
  on screen. An ad: the offer, a reason to come, a call to action. An explainer: actually explain,
  cause to effect, in plain words. Size: at most 2 words a second of a length the user gave (40
  for 20 seconds; Chinese characters and kanji count 4 a second, kana 7, Hangul 5); without
  one, about 35 words (30 to 40), about five breaths, a video of about 20 seconds. Write natural
  sentences in breaths of 6 to 9 words, each naming something to show: the picture changes at
  each sentence end, and at a comma, semicolon, colon, or dash where the voice pauses with at
  least 6 words on each side of it; a sentence with a comma after fewer than 6 words is one
  breath and stays within 9 words. The hook is one breath of at most 7 words with no comma: it
  is the first shot, and the preview. The voice sets the video's length, and the priced first
  part and the user's yes cover the rest. No stage directions, labels, or
  hashtags. A line a person says on camera goes in `spokenLine`.
- A picture the user supplied to start from goes in `startFrameUrl`.
- Nothing else unless the user asked for it (`scenes`, `model`, `resolution`, `startWhole`).

If the listed tool has no `voiceover` field, it is an older version that charges each clip on
submit: follow its own description and inputs. Before several shots, tell the user the total cost
in vidIQ credits; wait for a yes only when they asked to see it first.

## After the call

When `videoStatus` is `confirm` or `plan_needed`, nothing started or was charged: relay the
result's question or next step, and on the user's answer call again as its `message` says.

When it is `started`, keep its `videoId` and reply at once with the words being voiced, what
started, what it charged, and what the rest costs, in the result's words; credits come only from
what the result states. Its `message` says which of three started: a preview, with the rest held;
a part, with the rest held and no preview ("Held, not charged"); or the whole video. Speak of a
preview, or of a card's button for the rest, only when the result says a preview started.
Where a card shows the video, do not poll. Without a card, call `vidiq_job_poll` with the
`videoId` until the preview or the whole video is ready, then give its link exactly as returned;
for a part with no preview, poll for nothing and ask the yes at once. On the user's yes, call
`vidiq_generate_video` with the held rest's `planId` alone.

Changes stay on this video through `videoId`: a `scene` with a `prompt` of what to change, a
longer `duration`, or `music` alone. A refused prompt needs new words from the user. To post,
follow `vidiq-publishing`. A `vidiq_motion_graphics` result gives an `mcpJobId`: report its
charge the same way and poll it with `vidiq_job_poll` until the `videoUrl` is ready.

## Do not

- Leave a voiced video's words to the server, or write words that describe the pictures.
- Ask for scene counts, shot lengths, a model, or a resolution.
- Ask a go-ahead before the first `vidiq_generate_video` call, or add a question beside the tool's
  own for the rest.
- Quote a price, length, or link the result did not give.
- Suggest or add a motion graphic, intro, or title card the user did not ask for.
- Start the rest without the user's yes, or resend a call because it is slow.
