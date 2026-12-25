# Clipping gameplay and streams

For footage where the best moments aren't only in the words: gameplay, a stream with a face cam, sport, an event. You find moments by their sound and by what's said, look at them, and cut by time.

The bar is the clips that travel: a person and a turn (a mistake, a reaction, a glitch), the streamer's face big on top, a headline that names them, big captions, a change every few seconds. A wide frame in a blurred band with a small title is the mark of a lazy repost, and clipping programmes turn it down.

Where this differs from the main skill (the headline, how long it stays, the clip's length), this file wins.

## Find the moments

1. **Import** with `section: "clips"`, as for any long video. Read the compact transcript: the streamer's lines and the game's are both in it, and a reaction ("no way", a laugh, a shout) marks a moment. If it reads like nonsense, the language was heard wrong: ask, then `import_video` with `project` and `language`.
2. **`get_frames` with `moments: true`.** ReelCut reads the video's own sound and returns where it jumps above the minute round it (a crash, a win, a scream), with one labelled still at each. Ask for up to 24 on a long session.
3. **Keep what a stranger would send to a friend:** something goes wrong, a game character does something odd, a glitch, a win nobody saw coming, the streamer losing it. Drop driving, scenery, menus, loading screens and cutscenes (the game's film, not the player's doing). Loud is a hint, not a verdict.
4. **Look round each keeper.** `get_frames` with `storyboard: true`, the `clip`, and `from` about 20 s before the moment `to` about 15 s after, `count` 12-16. The payoff can land 15-30 s after the loud point: widen `to` if it hasn't come, and storyboard a busy 5-10 s again on its own to see what happens in it. `get_transcript` with `detail: "sentences"` over the same words gives each line's seconds.
5. **Nothing stood out?** Storyboard the whole video (`count: 24`), then the stretches that look busy. A session can hold no clip; say so.

## Shape each clip

- **One moment, 10-35 s**, cut by time: `{"clip": "a", "start": 754, "end": 781}`. It plays exactly as cut.
- **Start on the moment:** the line or action that sets it up, not the walk towards it. **End on the punchline** or the first second of the reaction.
- **Cut dead air, not silence.** In gameplay the action often sits between the lines, so look at a stretch before you cut it. Only one where nothing happens on screen goes (end one segment, start the next after it), and no piece you keep is under 2 s.
- **Something changes every few seconds.** Split at the lines and give later segments a `zoom` that rises to the punchline (1.12, then up to 1.3 on the last line). With the cam on top the zoom closes in on the middle of the game: what matters must still be in shot, or zoom less.
- **The headline is what a fan would caption it:** who, and what happens, without the ending: "Zerkaa walks straight into a trap in GTA 6 😭". Name the streamer (ask if you don't know). One emoji at most. No `*stars*`: a plain white box reads as the app's own text, a highlighted word as a template. `hook.duration` is the clip's length; it stays up.
- **Captions whenever anyone talks**, streamer or game: `style: "bold-pop"` (white capitals, black outline, the spoken word in yellow), `words_per_line: 3`. You can't hear it: with `word_edits` fix only what the stills make certain (a name, a line the game's own subtitles show). Off only when nobody speaks.
- **One sound on the punchline:** `add_sound` on its `word`, or `at` its second in the reel when the punchline is an action. `get_plan` with `catalog: "sounds"` says when each fits (`boom`, `bonk`, `record-scratch`). One, not five.
- **`audio: {clean_voice: false}`, always.** Clean voice keeps the voice and takes the game out.

## Pick the layout

`reframe.layout`, for the whole batch or one reel:

- **`stack`**: the streamer's cam on top (about 40-48% of the height), the game beneath. The default whenever there is a face cam. Look at a raw still (`get_frames` `times`), read the cam's box off it and pass `cam: {x, y, w, h}` as shares of the frame's width and height from the top-left (a cam in the top-right corner is about `{x: 0.79, y: 0, w: 0.2, h: 0.33}`), leaving out a name banner under the face. Without `cam` it's guessed round the face found, which in a game may be a character: check `preview_frames`. The headline sits on the line where cam meets game; captions at `position: "middle"` sit right under it. `offset_x` slides which part of the game shows.
- **`fill`** (the default crop): no face cam. The action big, `offset_x` to slide it. Captions `lower`.
- **`whole`**: the whole frame over a blurred copy of itself. Only when the full frame must be read (a scoreboard, a map) or the creator asks for it.

## An example

```json
create_reels {
  "platform": "tiktok",
  "reframe": {"layout": "stack", "cam": {"x": 0.79, "y": 0, "w": 0.2, "h": 0.33}},
  "audio": {"clean_voice": false},
  "captions": {"style": "bold-pop", "words_per_line": 3, "position": "middle", "word_edits": {"542": "sink."}},
  "reels": [
    {"title": "The trap", "hook": {"text": "Zerkaa walks straight into a trap in GTA 6 😭", "duration": 15},
     "segments": [{"clip": "a", "start": 306.2, "end": 307.3},
                  {"clip": "a", "start": 308.9, "end": 312.7},
                  {"clip": "a", "start": 312.7, "end": 318.7, "zoom": 1.12},
                  {"clip": "a", "start": 318.7, "end": 322.0, "zoom": 1.3}]}
  ]
}
```

Then `add_sound {"reel": 1, "sound": "boom", "word": 559}` on the punchline.

## Before you report

`preview_frames` on each reel, at a moment someone is speaking and at its last second: the face in the cam is whole and big, the headline names the person and sits clear of the face, captions show (the style check warns if a title hides them), and the action is in shot at the closest zoom. `get_plan`'s list of what to fix is written for talk: where the action is the point, leave "start on the line" and "end on the last word" be.

Report one line per clip, and `export_video` with `reel: "all"` when they approve.

## Whose footage

Clip what the creator recorded, or what they've been given to clip (a streamer's or a brand's clipping programme). If it's plainly someone else's video with no say-so, tell them it needs the owner's permission before you post it for them.

Paid programmes ask for an edit that is the clipper's own: the headline, captions, cuts and zooms above are that; a crop with auto captions is not. Read the programme's brief for its own rules (a tag, a handle on screen, a length) before you export.
