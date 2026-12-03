---
name: vidiq-video-generation
description: Use this skill before making a new video with vidIQ connected. It covers any request to generate, make or create a video, clip, animation, b-roll, ad, Short, Reel or TikTok, such as 'make a 20-second video about surfing in Santa Cruz', from a prompt, a script or pictures. vidIQ's video models generate real footage of people, places, products and stories in motion, with voiceover, captions and music, which code rendering cannot. It uses vidIQ credits, starting a first part and stating the rest's price before making it. Not for editing a video file the user supplied (vidiq-video-editing), or for charts, diagrams and code-rendered motion graphics asked for as such. For a narrated YouTube Short for the creator's channel, from idea to post, use vidiq-idea-to-short.
---

# vidIQ Video Generation

Read [Live surface notes](references/live-surface-notes.md) first.

Make the new video the user asks for with `vidiq_generate_video`: generated footage, not frames
drawn with code. If that tool is not available in this chat, say that vidIQ's video tool is not
connected, then offer the host's own method.

## Choose in one step

- Footage of real-looking or cinematic things (people, places, animals, products, events, a
  story, an ad, b-roll): `vidiq_generate_video`. This is the default for "make a video about X".
- A chart, diagram, kinetic text, title card, or UI-style animation the user wants drawn: say that
  vidIQ's `vidiq_motion_graphics` renders these, and otherwise use the host's own method.
- An edit of a file the user supplied: `vidiq-video-editing`. A narrated YouTube Short for the
  user's channel, from idea to post: `vidiq-idea-to-short`.

## Start it

The tool starts only a first part within the user's balance and holds the rest for their yes, so
the request to make the video approves the first call. Ask nothing before it unless the subject
is missing. If the listed tool has no `voiceover` field, it is an older version that charges each
clip on submit: follow its own description and inputs instead. Before several shots, tell the
user the total cost in vidIQ credits; wait for a yes only when they asked to see it first.

Call `vidiq_generate_video` once with:

- `prompt`: the user's request, whole, in their words; never words to be heard.
- `duration`: only when the user gave a length ("20 second video" is `20`).
- `aspectRatio`: only when the user said or implied a shape: `9:16` for a Short, Reel, TikTok,
  or vertical video; `16:9` for widescreen, landscape, or a regular YouTube video.
- `voiceover`: always. `"on"` when the user wants spoken words or the video carries a narrator (a
  story, an explainer); `"off_user_declined"` when they refuse a voice; `"off_not_suited"` for
  visuals alone, a music clip, or people talking on screen.
- `narration`: only words the user gave for a narrator, character for character. A line a person
  says on camera goes in `spokenLine`.
- A picture the user supplied to start from goes in `startFrameUrl`, as the tool describes.
- `scenes`: only the user's own shot list. Leave out `model`, `resolution`, and `startWhole`
  unless the user asked for them.

## After the start

Follow the result's `message`, and keep its `videoId`. Reply at once, in the result's words: what
started, what it charged in vidIQ credits, and what the rest costs. Where the result says a card
shows the video, do not poll: the card shows progress and the button for the rest. Without a card,
read [Job lifecycle](references/job-lifecycle.md), poll `vidiq_job_poll` with the `videoId`
until it is ready, and give its link. On the user's yes in the chat, call `vidiq_generate_video`
with the result's `planId` alone. With no `planId`, the whole video started and no second yes
comes.

Changes stay on this video through `videoId`: a `scene` with a `prompt` of what to change, a
longer `duration`, or `music` alone. A refused prompt needs new words from the user. To post the
video, follow `vidiq-publishing`; to turn it into a narrated Short for their channel, follow
`vidiq-idea-to-short`.

## Do not

- Render a substitute with code, ffmpeg, or slides when the user asked for footage.
- Ask for scene counts, shot lengths, a model, or a resolution.
- Ask a go-ahead before the first call, or add a question beside the tool's own for the rest.
- Quote a price, length, or result the tool did not state.
- Start the rest without the user's yes, or resend a call because it is slow.
