# Review loop

Use live tool schemas. If a review tool is missing from this connection, say so; do not invent
calls.

## Open a review

`vidiq_review_open` takes one video:

- **A video vidIQ made** (a finished `vidiq_compose`, `vidiq_generate_video`,
  `vidiq_motion_graphics`, or single-video `vidiq_edit_media` job): pass its `mcpJobId`. No
  upload is needed. Clips from `vidiq_generate_clips` need importing first.
- **Any other cut** (an export from the creator's editor, a local render, a link): import it
  with `vidiq_video_upload`, then pass the returned `uploadId`.
  - A public HTTPS link or a shared Drive link: pass it as `url`.
  - A file on a machine where you can run shell commands with internet access: use `localFile`,
    run the returned command once, then call `vidiq_video_upload` again with the `uploadId`.
  - A chat attachment or a sandbox that cannot reach vidIQ storage: ask for a link, or show the
    upload picker when the client has one.
- **An existing review**: pass its `reviewId` alone to reopen it.

Pass `atSeconds` to open on a moment the creator named. Repeating a call returns the same review;
it does not make another.

For a large local file that is only being reviewed, and only when ffmpeg is already installed,
upload a smaller copy instead: 720p H.264 (360p for a video over an hour) at the same frame rate
with faststart. A file with no fixed frame rate gets approximate note times; a constant-rate
copy avoids that. Never install anything for this, and keep the original for the final export.

## While the creator reviews

After the player opens, end the turn. Do not wait, poll, or call another tool. The creator saves
each note with Enter and tells you when they are done. Then read the notes once with
`vidiq_review_notes`. When the result is empty, call once more; if it is still empty, say no
notes are saved. Never ask them to submit again.

The player shows in apps that draw vidIQ's widgets: the Claude and ChatGPT apps, including
Claude Code inside the Claude app. A plain terminal draws nothing, and the result carries no
link. You cannot see which one the creator is in, so after opening a review from Claude Code
add one line: if no player appeared, they paste "Open my vidIQ review <reviewId>" into the
Claude or ChatGPT app with vidIQ connected, leave the notes there, and tell you here when they
are done. Read the notes here with `vidiq_review_notes` either way.

## Next version

Deliver the revised cut, import it the same way, then call `vidiq_review_open` with the new
`uploadId` or `mcpJobId` and the same `reviewId`. Earlier versions keep their notes and become
read-only. A note left on an earlier version stays on that version's timeline; when an edit
removed the footage it pointed at, say so instead of retiming it silently.

## Limits to state plainly

- A review collects the creator's notes. It is not your opinion of the video, a channel audit,
  or audience comments.
- An old video link can have expired. Re-poll the job, or call `vidiq_video_upload` with the
  `uploadId` to refresh it, rather than retrying the dead link.
- Report an import that failed with its reason. Do not start duplicate uploads to recover an
  uncertain one.
