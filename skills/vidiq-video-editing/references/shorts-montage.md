# Shorts montage from the creator's clips

Use this when the creator asks vidIQ to cut several clips of their own into one Short, Reel or
TikTok (a trip, an event, a week of footage, "the best moments"), and no editing workflow of
theirs is in play. When one is, theirs makes the cut.

## Collect the clips

- Import each clip with `vidiq_video_upload` as its description says. Imports are free.
- When the creator named the moments they want, use those. Otherwise ask one question: which
  clips, or which moments, matter most. Do not guess at footage you cannot see.
- Clips the creator does not own or may not reuse are not imported.

## Plan the cut

- `format: "vertical"`, under 60 seconds unless the creator asked for a length.
- Open on the strongest moment: the first 2 seconds decide whether a viewer stays.
- Change the picture every 3 to 4 seconds. Pick each moment inside a clip with
  `startFromSeconds`; a scene runs no longer than its clip plays from there.
- Use `cut` between scenes. Add `fade` or another transition only where the creator asked or
  where the story changes place or time.
- Keep the creator's order when it tells a story (a day, a build, a before and after).
  Otherwise order for energy: hook, build, best moment last.

## Sound

Choose one, from what the creator said:

- **Their own sound**: footage of people talking, or a moment whose sound is the point. Set
  `keepNativeAudio: true` on those scenes. Add captions of that speech with
  `captions.speechFrom: "native_audio"` only when asked.
- **Music**: a track the creator supplied, or one made for the montage. When they have not said
  how it should sound, offer styles with `vidiq_audio_style_list` (free), then make the track
  with `vidiq_audio_generate`. Pass it as `music` with `loop` when it is shorter than the cut.
  Cuts do not snap to the beat; do not promise beat-matched edits.
- **A voiceover**, only when the creator wants one: make it with `vidiq_voiceover_generate` and
  size the scenes to it.

Add `soundEffects` or text `overlays` (a title, a hook line) only when the creator asks for them.

## Cost and delivery

Before the first paid call, tell the creator in one line what will be charged: the music track
and the composition, each priced as its tool's description states. Then call `vidiq_compose`
once with every scene. Poll `vidiq_job_poll` with its `mcpJobId` until done and give the
`videoUrl` exactly as returned. Changes after that are a new composition from the same scene
list with the change applied; keep everything the creator did not ask to change.
