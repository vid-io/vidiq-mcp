# Write a Short's narration

The script is the narration, word for word: `vidiq_generate_video` makes the voice first, gives
each sentence its own shot, and cuts the picture to the voice. Every word you write is heard,
and every sentence is something to show.

## Size

- Aim for about 60 to 110 words, roughly 25 to 50 seconds spoken. Go longer only when the creator
  asks; YouTube treats an upright video of up to three minutes as a Short.
- Measure the final words once with `vidiq_before_stating_script_length` and report the runtime
  as an estimate. The finished video's real length comes from the voice; the result states it.
- Write sentences of about 5 to 14 words. Each becomes a shot of a few seconds; a long sentence
  is split between its words, which reads less cleanly.

## Shape

1. **Hook, first line.** State the payoff, the stakes, or the surprise in at most about 12 words.
   No greeting, channel name, or "in this video".
2. **Body.** One idea per sentence, in the order the viewer needs them. Name something visible in
   each sentence (a hand, a tool, a place, a result) so its shot has a subject.
3. **Payoff, last line.** Deliver what the hook promised, and end there.

## An ask only when the creator wants one

By default the script has no call to action. Add one ask, as its last line, only when the creator
asked for one or named a goal that needs it, such as more subscribers or more comments; never more
than one. Give it a reason and keep it under about 10 words:

- **Subscribe** for a goal of subscribers: "Subscribe for one fix like this every week." A
  narration that asks viewers to subscribe can show an animated Subscribe button over those words;
  mention it only once the result or card shows it.
- **A comment question** for a goal of comments: "Which one would you pick? Tell me below."
- **A follow, or a pointer** to something the creator already has, such as a longer video. Name
  it; do not promise a link the post will not carry.

## Write for the voice

- Write in the audience's language; the narration is spoken in the language it is written in.
- Write numbers, units, and names the way they should be said.
- Leave out stage directions, speaker labels, emojis, hashtags, and on-screen text cues: anything
  in `narration` is read aloud. Put the look in `prompt` instead.
- Keep claims to what the creator can stand behind; a Short's speed does not prove a method is
  quick.

## Worked example: from the creator's channel

The creator asks, openly, "make me a Short for my channel". They run a home-baking channel, and
`vidiq_channel_videos` with `videoFormat: "short"` and `popular: true` shows that their quick
troubleshooting Shorts clearly outperform their recipe Shorts. That makes the pick clear, so the
assistant writes "why banana bread sinks" and starts it in the same turn, naming two other
troubleshooting angles in the reply. With a named topic it would also go straight to the script
and the call. The creator asked for no call to action, so the script ends on the payoff. Script, 86
words:

> Your banana bread sinks in the middle because it isn't done yet.
> The edges set first, so the top looks ready long before the center is.
> Skip the timer and grab a skewer.
> Push it into the very middle of the loaf.
> If wet batter clings to it, bake ten more minutes.
> Cover the top with foil so it doesn't burn.
> Then let it cool in the tin for fifteen minutes before you turn it out.
> The skewer, not the clock, tells you when it's done.

In the same turn as the script, the call is:

```json
{
  "prompt": "A YouTube Short for my baking channel on why banana bread sinks in the middle. Look: a bright home kitchen, close-ups of the loaf, a skewer, hands, warm daylight.",
  "narration": "Your banana bread sinks in the middle because it isn't done yet. The edges set first, so the top looks ready long before the center is. Skip the timer and grab a skewer. Push it into the very middle of the loaf. If wet batter clings to it, bake ten more minutes. Cover the top with foil so it doesn't burn. Then let it cool in the tin for fifteen minutes before you turn it out. The skewer, not the clock, tells you when it's done.",
  "voiceover": "on",
  "aspectRatio": "9:16"
}
```

## Worked example: the creator's own script

A personal-finance creator pastes a script and asks for a Short from it:

> Hi everyone, today I want to talk about the fifty thirty twenty rule.
> Fifty percent of your pay goes to needs.
> Thirty percent goes to wants.
> Twenty percent goes to savings and paying off debt.
> If your rent alone takes half, start with the twenty and build from there.
> Which part is hardest for you? Tell me in the comments.

The assistant starts the video with their words at once: the `narration` is their script exactly,
greeting included. In the reply to the start, beside what started and what the rest costs, it
offers one change, once: open on the payoff instead of the greeting, for example "Here's how to
split every paycheck in ten seconds", which would start a new, charged first part with that line.
The comment question is the creator's own line, so it stays; the assistant adds no ask of its own.
The call is:

```json
{
  "prompt": "A YouTube Short explaining the 50/30/20 budgeting rule. Look: a clean flat-lay desk, cash split into three glass jars, a calculator, soft natural light.",
  "narration": "Hi everyone, today I want to talk about the fifty thirty twenty rule. Fifty percent of your pay goes to needs. Thirty percent goes to wants. Twenty percent goes to savings and paying off debt. If your rent alone takes half, start with the twenty and build from there. Which part is hardest for you? Tell me in the comments.",
  "voiceover": "on",
  "aspectRatio": "9:16"
}
```

Neither call names a duration, scenes, a model, or a resolution: the voice sets the length and
the tool plans the shots.
