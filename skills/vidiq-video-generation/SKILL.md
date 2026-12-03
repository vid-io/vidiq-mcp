---
name: vidiq-video-generation
description: Use this skill before making a new video with vidIQ connected. It covers any request to generate, make or create a video, clip, animation, b-roll, ad, Short, Reel or TikTok, such as 'make a 20-second video about surfing in Santa Cruz', from a prompt, a script or pictures. vidIQ's video models generate real footage of people, places, products and stories in motion, with voiceover, captions and music, which code rendering cannot. It uses vidIQ credits, starting a first part and stating the rest's price before making it. Not for trimming or editing a video file the user supplied (vidiq-video-editing); for a chart, diagram, GIF, spinner or slideshow drawn from the user's own data or text; or for a script with no video asked for. For a narrated YouTube Short for the creator's channel, from idea to post, use vidiq-idea-to-short.
---

# vidIQ Video Generation

Make the new video the user asks for with `vidiq_generate_video`: generated footage, not frames
drawn with code. If that tool is not available, say that vidIQ's video tool is not connected and
offer the host's own method.

## Choose in one step

- Footage of real-looking or cinematic things (people, places, animals, products, events, a
  story, an ad, b-roll): `vidiq_generate_video`. This is the default for "make a video about X".
- Something drawn from the user's own data or text (a chart from numbers, a diagram, a GIF or
  spinner, a slideshow of their bullet points): not this skill. Use the host's own method; vidIQ's
  `vidiq_motion_graphics` can render animated text, stat cards, and bar charts if they want it.
- Trimming or editing a file the user supplied: `vidiq-video-editing`. A script with no video
  asked for: write it and make nothing. A narrated YouTube Short for their channel, from idea to
  post: `vidiq-idea-to-short`.

## Start it

The tool starts only a priced first part and holds the rest for the user's yes, so the request
approves the first call: ask nothing before it unless the subject is missing. Call
`vidiq_generate_video` once with:

- `prompt`: the user's request, whole, in their words; never words to be heard.
- `duration`: only when the user gave a length ("20 second video" is `20`).
- `aspectRatio`: only when the user said or implied a shape: `9:16` for a Short, Reel, TikTok, or
  vertical video; `16:9` for widescreen, landscape, or a regular YouTube video.
- `voiceover`: always. `"on"` when the user wants spoken words or the video carries a narrator (a
  story, an explainer); `"off_user_declined"` when they refuse a voice; `"off_not_suited"` for
  visuals alone, a music clip, or people talking on screen.
- `narration`: only words the user gave for a narrator, character for character. A line a person
  says on camera goes in `spokenLine`.
- A picture the user supplied to start from goes in `startFrameUrl`.
- Nothing else unless the user asked for it (`scenes`, `model`, `resolution`, `startWhole`).

If the listed tool has no `voiceover` field, it is an older version that charges each clip on
submit: follow its own description and inputs. Before several shots, tell the user the total cost
in vidIQ credits; wait for a yes only when they asked to see it first.

## After the call

When `videoStatus` is `confirm` or `plan_needed`, nothing started or was charged: relay the
result's question or next step, and on the user's answer call again as its `message` says.

When it is `started`, keep its `videoId` and reply at once with what started, what it charged,
and what the rest costs, in the result's words; credits come only from what the result states.
Where a card shows the video, do not poll: the card shows progress and the button for the rest.
Without a card, call `vidiq_job_poll` with the `videoId` until it is ready, then give its link
exactly as returned. On the user's yes, call `vidiq_generate_video` with the held rest's `planId`
alone. When the result holds nothing back, the whole video started.

Changes stay on this video through `videoId`: a `scene` with a `prompt` of what to change, a
longer `duration`, or `music` alone. A refused prompt needs new words from the user. To post,
follow `vidiq-publishing`.

## Do not

- Render a substitute with code, ffmpeg, or slides when the user asked for footage.
- Ask for scene counts, shot lengths, a model, or a resolution.
- Ask a go-ahead before the first call, or add a question beside the tool's own for the rest.
- Quote a price, length, or link the result did not give.
- Start the rest without the user's yes, or resend a call because it is slow.
