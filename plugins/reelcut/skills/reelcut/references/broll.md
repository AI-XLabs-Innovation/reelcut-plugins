# Video b-roll over what's said

B-roll is other footage over the creator's voice: the picture cuts away to a clip that shows what they're saying, the voice plays on, the captions stay. `add_broll` finds clips and places them; each cutaway is a scene you change, swap or remove by its id.

## When a line earns one, and when the face stays

- **Cut away** on a line that names something the viewer could see: a place ("I moved to Lisbon"), a thing ("this espresso machine"), an action ("I ran every morning"), a number made visual (a crowd for "ten thousand people"), a moment everyone knows (a film scene for a feeling or a joke), or the clip the reel is about.
- **Keep the face** for the hook's first second (it's why people stop: never cover it unless they ask), feelings and confessions, a punchline's delivery, the call to action, and any line where their expression is the point.
- On a talking head, about one cutaway every 5–10 s. Denser (every 2–4 s) only for a montage, a list or a vlog, or when they ask. A reel that's all b-roll loses the person.

## Picking the source

1. **Their own footage first:** `source: "yours"` searches their b-roll folder, clips they imported with no speech in them, and clips they used before (`my:` ids). Free, offline, really theirs. If they tell you where their b-roll lives, `folder` once; ReelCut reads it in the background and never moves or changes a file.
2. **Stock for a literal line:** `source: "stock"`, `query` what's on screen in 2–4 words ("coffee pour", "city at night", "hands typing"), not the line itself. Free (Pexels, Pixabay). Credit them in the post caption ("Video by Jane Doe on Pexels"): the reply gives the line.
3. **A film or TV moment for a feeling or a joke everyone knows:** `source: "scenes"` with `line` (the words said in it, exactly) and `title` ("Friends S2E5" for a show), or `describe` when the line isn't known. 12 credits, charged only when the clip arrives; nothing found is free. A few seconds, for commentary or a joke, never the whole scene. A slow one answers `job`: call again with it.
4. **A TikTok or Instagram clip** when the reel is about that clip or a meme: the link they pasted (`clip: "<link>"`), or `source: "clips"` to search (1 credit). Other people's: short, credited, for commentary.

A source that isn't switched on says so: use the others, and don't offer it again.

Paid ones answer the price first: tell the creator in a sentence, call again with `credits` on their yes (one yes can cover the video's). Vary the sources across a reel, and never use the same clip twice.

## Look, then place

Every find answers ids and a contact sheet: pick by what's on screen, never by a title, and never place a clip you haven't seen. `clip` with a link or file shows its frames first.

```json
{"place": [
  {"clip": "lib:3f2a9c1e0b", "word": 14, "until_word": 19},
  {"clip": "pexels:3571264", "word": 31, "until_word": 35, "from": 2},
  {"clip": "my:titanic-king-world-k3pa", "word": 52, "seconds": 2.5, "sound": true}
]}
```

- **Timing:** start on the word that names the thing (`word`), end on the line's last word (`until_word`), or `seconds` (default 3). 1.5–3 s each; longer only for a montage.
- **`from`:** where in the clip it starts: the pour, the punch, the line. "yours" lists each clip's shot starts.
- **A clip shorter than its words** ends with the clip and the face comes back (`length: "shorten"`, the default). `hold` freezes its last frame (fine for a still view), `loop` replays it (fine for ambience, never for an action).
- **Fit:** `fill` (default) crops a wide clip to fill the tall frame, centred: check the reply's sheet that the subject survived. `whole` (black around it) only when they ask.
- **Placement:** `fullscreen` (default); `window` keeps them in a corner over the clip (a demo, a reaction); `split` shares the frame.
- **Sound:** off by default, the voice carries the reel; `sound: true` when the clip's own sound is the point (a film line, a crowd's roar), under the voice.

**B-roll for the whole reel** is one call: read the transcript, pick the lines that earn a cutaway, find a clip for each (theirs first), look at the sheets, then one `add_broll` with every cutaway in `place`. It's one version, so one undo takes it back. Then `preview_frames` across it and fix what you see.

**Change one:** `{id: "broll-2", clip: "<another id>"}` swaps the clip and keeps the moment; `{id, word, until_word}` moves it; `{id, remove: true}` takes it out.

## A reference with b-roll

`study_video` names a reference's cutaways (shots away from the speaker while the voice goes on). Remake each on the creator's own words with `add_broll`, their footage or stock, never the reference's.
