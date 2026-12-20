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

Choose one based on the creator's request. Get cost approval before starting paid work.

- **Their own sound**: footage of people talking, or a moment whose sound is the point. Set
  `keepNativeAudio: true` on those scenes. Add captions of that speech with
  `captions.speechFrom: "native_audio"` only when asked.
- Use **existing music** only when the creator supplies a track they have permission to use.
  If they request music without a track, ask for one or offer to keep the clips' original sound.
  Pass the track's HTTPS URL as `music.audioUrl`.
  Set `music.loop` to `true` if the track is shorter than the cut.
  Do not promise cuts that match the beat.
- **A voiceover**, only when the creator wants one: make it with `vidiq_voiceover_generate` and
  size the scenes to it.

Add `soundEffects` or text `overlays` (a title, a hook line) only when the creator asks for them.

## Cost and delivery

Before the first paid call, show the costs of composition and any requested voiceover.
Include the total in credits. Use the tools' prices and label any upper bound.
If a price is unknown, pause and offer a version you can price, such as the clips' own sound.
Wait for the creator's explicit approval before starting paid work. Reuse approval only
within the agreed scope and budget.

Prepare any approved voiceover first. Call `vidiq_compose` once with every scene.
Poll `vidiq_job_poll` with its `mcpJobId` until done and give the `videoUrl` exactly as returned.
Changes after delivery cost another composition. Check approval again and keep everything
the creator did not ask to change.
