# An outline round the person

A line that follows the speaker's silhouette frame by frame, for a stretch of the reel. Add it with `add_overlay`, tied to words like any overlay:

```json
{"overlays": [{"kind": "outline", "word": 27, "until_word": 43}]}
```

- **Hand-drawn (the default):** a white pen line a little outside them that boils like hand-drawn animation, a new wobble every few frames. Pair it with a doodle or two beside them, one at a time: a `doodle` sticker or a mark (`scribble`, `star`, `sparkle`).
- **Paper cut-out:** `"boil": false` is a thick white sticker border with a soft shadow. It reads best over a scrapbook backdrop: an `add_scene` with `placement: "behind"` that paints the whole frame (paper, torn tape, scribbles), or `update_plan` `background` with a picture. Backdrop, then border, then the person.
- **Words along it:** `text` runs a short line round them, just outside the line: centred over the head, reading clockwise, in a brush hand beside the drawn line, a heavy sans by the border. Up to 80 characters; too long for the outline, it shrinks, then ends in "…". `size` sets the words' size as a share of the frame (default 0.045).
- **Colour:** white unless `accent` says (a hex or a name); the words take it too.
- **When:** the few lines that matter, 2–8 s, one outline at a time; `until_word` sets its end.
- It needs a person in shot. The first one finds the person in every frame on this Mac (free; about a minute for a long video), as a background swap does. With nobody in shot nothing is drawn, and where they leave the frame the line leaves with them. It isn't drawn under a cutaway, split or window scene.
- Check it with `preview_frames` at its times. Change it (`boil`, `accent`, its words) or remove it with `update_plan(overlays: [{id, …}])`. The creator sees it as a block on the timeline.
