# A story told over pictures

For a story or explainer made of stills and a voice ("the story of the first YouTube video"), and for a reference that travels from picture to picture (a story reel, an animated explainer). It's worth the work: never one quick pass. The built-ins below do the drawing; you name them.

## 1. Study, then plan on the words

- **A reference?** `study_video` it first. Its `Motion` line gives hard cuts against travelling joins (whip, push in, wipe…), the share of frames with strong motion and with almost none, and the change second by second; its recipe names the story shot's joins that match. Copy the rhythm and the kinds of moves, never its pictures, words or sound.
- **The narration.** The creator's own recording: `import_video` with the sound file as `paths` (several files in order). It comes in as a blank video carrying it, transcribed, so everything lands on its words: shots, captions, sounds. An AI narration: `add_sound` `say` on a blank canvas (price first; it's AI, say so), then `import_video` the file its reply names.
- **The pictures.** Theirs (a file, or one kept from their videos: `get_plan` `catalog: "yours"`, free), or `add_overlay` `pictures` (a Pinterest search, 1 credit, price first): show the best three, use their pick, never generate one. One picture a shot; a still of real footage (`{word: N}` or a file) where the story has it.
- **Plan the beats.** `get_transcript`, then a shot per phrase that changes what we see (2–4 s), each starting on its first word. Mark the words that carry it: the number, the name, the date, the turn. Those get a punch step, words on a surface, a card, or a sound.

## 2. Build: one `add_scene` per shot

`add_scene {id: "s03", template: "story shot", from_word, to_word, slots: {picture, move, join, …}}`. Shots lie end to end by themselves (each runs until the next starts), and each one's join travels from the shot before, landing as its first word is said. The reply says what it found (the subject cut out, a surface in the picture); check its sheet.

| Slot | Values |
|---|---|
| `picture` | a file, a pictures id (a search's, or theirs: `my:…`), or `{word: N}` |
| `move` | `push` (default), `pull`, `rise`, `fall`, `left`, `right`, `drift`, `reveal` (tight on the subject, pulls back), `hold` (still). It arrives fast, overshoots a touch, settles, keeps drifting the way it came, and steps in by itself on each sentence's stressed word, numbers and names. |
| `join` | from the shot before: `whip` (`whip-left`, `-right`, `-up`, `-down`), `fly-through` (into the last shot's surface: give that shot one), `wipe` (the last shot's subject sweeps across), `silhouette` (this subject's glowing outline grows into it: a person appears), `pull-back` (the last shot was on this one's screen), `zoom-blur` (a hard hit on a word), `flash` (the big reveal), `cut` |
| `punch` | words that also get a punch in and a hit, `"really, really, really"` |
| `surface` | `auto` finds a screen, a sign, a window; or four corners `x,y x,y x,y x,y` (0–1 of the picture, clockwise from top left) |
| `text`, `text_in` | words set on the surface in perspective, lines split by `/`: `assemble`, `flicker` (a sign lights), `type` (a screen), `flip` (a split-flap date) |
| `inset`, `screen` | a picture, or a video (`speaker`, a file), on the surface behind glass |
| `callout` | brackets lock on, a line draws out to a card that types: `"DEAL / 9 OCT 2006"` (focus `x,y` aims it) |
| `tag`, `title`, `subtitle` | a typed place tag; big lines landing word by word (`*CUT*` sits on a caption-yellow block, `highlight` names another colour); small lines under the title |
| `grade`, `sound` | one look for every shot (`film`, `warm`, `cool`, `mono`, `archive` for old footage); `off` silences its own sounds |

- **Vary the joins:** never the same one twice in a row; travelling joins on most shots and a hard cut only where a beat wants silence (match the reference's numbers). A whip changes place or time, a fly-through goes into something the last shot shows, a wipe follows a figure, a pull-back reveals a screen, a silhouette brings in a person.
- **A video on a surface or a laptop in shot:** `screen`; it plays on through the next shot's join (a pull-back keeps it on the new screen). Over the creator's own footage (no story shot): the built-in `surface`, an overlay.
- **Words land settled** 0.9 s before the shot ends. On a short shot they land sooner, and the reply says so: give that shot more words (`to_word`) or fewer letters.
- **The ending:** `title: "Comment / “*CUT*”"`, `subtitle: "and we'll send it / free on the Mac"`, one shot.

## 3. Captions and sound

- `update_plan` `captions: {style: "pill"}`: a word or two in mono on a small dark pill. Fix misheard names and numbers with `word_edits`, and hide the caption (`""`) where a title or the surface already says those words.
- Each shot brings its own sounds at the house levels: a move sized to its join, hits on punch steps, the card's lock-on and typing, ticks as words land. Add the rest with `add_sound` `pattern` (`references/sound.md`): `open` on the first word, `reveal` on the biggest number, `count` or `list` where they fit, `breath` before the call to action, `close` at the end; `music` underneath. Liked? `add_sound` `save` keeps the design for the next one.

## 4. Check it before showing it

1. Every shot's sheet as it builds; `preview_frames` at each join's time (just after each shot's start), not only the held frames: is the join readable, does the text sit on its surface, nothing cut off by the platform's buttons?
2. `export_video` `quality: "draft"`, then `study_video` the reference with `project`: hard cuts, travelling joins, strong motion, rests and the per-second curve, yours beside it, with what to change. Fix what falls short (more travelling joins, faster arrivals, punch steps, rests between moves), export again, compare again.
3. Then hand it over, and say plainly what still differs from the reference ("its pictures move in 3D layers; ours move as one with the subject lifted").

## Pictures and voices that aren't theirs

Pictures from a search are other people's: credit the posters in the post caption, and use them for commentary, not as the creator's own. Real people in a story: facts only, nothing they didn't do or say. An AI voice is labelled AI when posted. Copy a reference's style, never its pictures, words, voice or music.
