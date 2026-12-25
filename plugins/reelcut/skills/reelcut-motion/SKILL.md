---
name: reelcut-motion
description: Real motion design inside a creator's own video with ReelCut's add_scene and study_video: kinetic type that lands on the words, an app in a phone or laptop, animated numbers and charts, maps and routes, a 3D product spin, Vox-style collage and the paper cut-out documentary look (painted brush strokes, ransom-note letters, torn photos), designed captions, written as HTML, CSS and JS that ReelCut renders on the Mac frame by frame. Use this whenever someone wants motion graphics, animated text or titles, "make it look like MKBHD / Vox / Johnny Harris", a mockup of their app, a chart, a map, a counter, a collage, hand-drawn or brush strokes, cut-out letters or a custom caption style, or shares a video and says "make it look like this", or wants a whole video with no footage ("explain how rockets launch in 15 seconds"), even if they never say "motion" or "scene". Plain captions, hook titles, stats and stickers are the reelcut skill's update_plan and add_overlay.
---

# Motion design with ReelCut

A scene is a few seconds of real motion design placed in the creator's edit: you write it as HTML, CSS and JS, timed to their words, and ReelCut renders it on their Mac as a clip that plays in the preview and the export. It can be a cutaway that replaces the picture, a layer over the speaker, one half of a split, the frame around the speaker in a window, a backdrop behind them, or their captions.

**Reuse before you write.** For any animation, first the best fit among the creator's saved animations (`get_transcript` names them) and the built-in ones (all listed below, by style; each a skill, to the creator), by name, with no guide and no code: `add_scene {id, template: "money counter", from_word, to_word, slots: {to: 2000}}`; `add_scene {template: "<name>"}` gives its slots, `template: true` lists all. It's checked like code and comes out the same every time. Write one, and read the guide, only when none fits or the creator wants what none does (say so in a few words), or to change more than its slots. The reply's last line names the skill used and others that fit those words: after saying what you did, offer them in a line. "Use gold word instead" is the same `id` with the other `template`: it keeps the moment, the words and the colours.

**Read the motion guide once, before your first scene:** the MCP resource `reelcut://motion-guide`, or `add_scene` with `guide: true` if your client can't read resources (the same text: read one, once). It has the `rc` API, placements, timing, assets, slots and libraries, the taste rules with their numbers, the workflow, how to copy a reference, caption scenes, the legal line, the kit (`rc.kit`), the layout rules, and an index of the tested patterns and worked examples, a line each on when to use it.

**Then read only the one to three worked scenes you'll start from**, whole, by the name or id in the index: `add_scene` with `guide: "money counter"` (a list for several: `guide: ["chapter title", "money counter"]`), or the resource `reelcut://motion-guide/money-counter`. Never fetch them all, and never the same one twice: what you've read stays in this chat. This skill carries no copy of the guide.

## When a scene is worth it

Scenes are for the moments that matter, not every sentence: one to three in a 30-second reel, more in a long YouTube video. Reach for one when a moment has something to show:

| The creator says | A scene |
|---|---|
| a number, a price, a result | the number counts up to its value and lands as it's said (`money counter`, `stat slam`, `odometer`) |
| "three things", "step one" | the list builds item by item on the words (`process steps`) |
| their app, a website, a tool | the screen recording plays inside a phone or browser (`app in a phone`, `website in a browser`) |
| a place, a trip, a distance | a map with the country lit or the route drawn |
| a claim, a quote, a headline | the document pushes in with the line highlighted (`article push-in`, `quote card`) |
| this vs that | a head-to-head or a bar chart (`head to head`, `bar comparison`) |
| "ranked", best to worst | a tier list, each item flying into its row as it's named (`tier list`) |
| the line the reel turns on | a title on the words, set big (`chapter title`, `key line, circled`) |
| a person or a detail in a photo, "this man" | the photo as a torn clipping, a dry brush loops the face, a note and an ink arrow point to it |
| a series, an episode, a chapter | its name in cut-out letters on paper, the episode on a brush swipe (`ransom title`) |
| a product, a gadget | it turns in 3D, lit like a studio shot (`3D product card`) |

Plain captions, the hook title, a single stat, a mark or a sticker don't need a scene: `update_plan` and `add_overlay` do those faster. When the speaker is the point (a punchline, an emotional line), add nothing.

## Every built-in animation, by style

Each by the name `add_scene {template}` takes; `add_scene {template: "<name>"}` gives its slots.

- **Showpieces**, film-grade 3D, full screen, 6–8 s: one for the reel's biggest moment. A number or a win: "foil balloons", "drone show", "stadium cards" (how many people), "night billboard", "goes viral", "cash pile", "minted coin", "skyline chart", "chart coaster" (ups and downs), "reach globe" (where they are), "country raised". A line: "word flight", "word pile" (too much to do), "struck match" (a hard truth), "glass shatter" (a belief broken), "clay title", "stitched word", "bird flock", "curtain up". A story: "metro map" (a career), "mountain climb", "maze out", "comic page" (them as the hero), "domino run" (one thing led to the next), "paper plane", "pop-up book" (day one). How it works: "gear train" (the missing part), "factory line", "brick build", "jigsaw", "brain map", "hourglass", "size lineup", "checkmate", "vault door" (a secret), "idea bulb". Money and time: "money flow" (where it goes), "burning money", "black hole" (hours lost). Things and people: "phone turn", "laptop open", "holo card", "string portrait", "gone in dust".
- **Titles:** "chapter title", "poster press" (a rule that hits hard), "glitch title" (plot twist), "chrome title" (a tech drop, version 2), "riso title" (aesthetic, a series name), "aurora title" (calm, night, wellness), "ransom title" (cut-out letters), "type marquee" (intros, part 3), "particle title", "mesh gradient", "watercolour title", "ink bleed".
- **Text effects:** "split flap" (a destination), "decode reveal" (tech and AI reveals), "redacted reveal" (the secret, a leaked number), "typo fix" (myth to truth), "word swap" (it's not A, it's B), "key line, circled" (the thesis), "text-mask zoom-through" (a hard chapter break), "slot roll" (not A or B: C), "scribble out", "stamp verdict".
- **Captions:** "kinetic captions" (hook or payoff), "paper tag captions".
- **Numbers and charts:** "money counter", "stat slam", "odometer milestone", "day card and countdown" (challenges), "bar comparison", "bar chart race" (a ranking over time), "growth line", "donut share" (73% of…), "people grid" (7 in 10 people), "gauge" (how hard, how risky), "stopwatch" (30 seconds), "head to head" (A vs B), "weighing scale" (this beats that), "tier list" (S to D), "results dashboard", "hand-drawn bar chart", "calendar streak", "paper timeline", "rating stars".
- **Screens and apps:** "app in a phone", "website in a browser", "screen tutorial with zoom" (with the face cam), "AI prompt and answer", "chat thread" (DMs), "social post as evidence", "notifications flood in", "cursor click", "code typing", "code diff", "terminal command", "audiogram", "ui world".
- **Explainers and products:** "process steps", "checklist" (ticked as you say it), "iceberg" (what it really took), "ring escape" (every try adds up), "explainer flow", "spec sheet", "product callouts", "3D product card", "myth / fact card flip", "quote card", "article push-in" (a headline as evidence), "the stack" (index cards), "liquid glass cards", "whiteboard, drawn by marker", "chalkboard", "chip row".
- **Maps and places:** "country highlight map", "paper route map", "globe turn to a place".
- **Paper, collage and photos:** "Vox collage" (a halftone cut-out on torn paper), "photo, circled in brush", "photo stack", "parallax photo", "headline wall", "evidence board", "before and after tear", "cut-out callouts", "taped note"; an idea over the speaker: "paper steps" (its line climbs or falls), "paper pile" (a lot, then gone), "paper row" (one changes), "paper fork" (two outcomes).
- **Openers and reveals over the speaker:** "shutter reveal", "aperture open", "peel reveal" (crafty, unboxing), "pixel reveal" (tech, gaming), "chapter wipe", "brush wipe", "glitch cut", "vhs camcorder", "film burn", "confetti win", "spotlight", "lower third", "news ticker", "doodle arrows", "signature sign-off", "pull-back reveal", "digital zoom", "mono swipe", "card burst", "face read-out".
- **Behind the speaker:** "frame break" (a card they pop out of), "couch wall" (pictures), "glass type", "orbit" (pictures or your reels), "depth scatter" (key words), "scene text" (two big words), "studio reveal", "curve text", "gold word".
- **Drawn by hand:** "ink sketch", "watercolour sketch", "crayon drawing", "one line" (over the speaker), "sketch note" (steps as doodles), "photo sketch" (their photo in pencil).
- **Technical drawings:** "blueprint", "exploded view", "isometric steps", "patent figure", "cross section", "wireframe spin" (3D).
- **Maths:** "equation write", "equation steps" (a derivation), "function plot", "area under curve", "circle to wave" (sine), "grid transform" (a matrix).
- **Characters and pixel games:** "cartoon sidekick" (reacts beside you), "cartoon talk" (says your line), "thought bubble", "pixel quest" (steps as a level), "level up" (an XP bar over you), "boss fight" (beat the problem).
- **Cut-outs and stick figures:** "freeze sticker", "magazine cover" (a hook, "the X issue"), "clone row", "silhouette", "vertigo", "ink figure, walks in and points", "two ink figures, talking".
- **Calls to action:** "spinning badge" (watch till the end, link in bio), "end card".

**Materials for a new scene**, all in `rc.kit` (the guide has the calls): paper and board scans `cardboard`, `kraft`, `chipboard`, `packing`, `newsprint`, `manila`, `creased`, `cork`, `concrete`, `plaster`, `painted`, `peeling`, `stained`, `grunge`, `canvas`, `linen`, `desk`, `osb`, `pine`, `white`; hand-drawn marks circle, underline, strike, cross, box, bracket, scribble, check, arrow and swipe; brushes ink, marker, dry and crayon; pictures that draw themselves (`k.sketch`) and handwriting (`k.write`); formulas (`k.math`); torn scraps, tape, stickers, halftone, grain, dust, light leaks and confetti. Caption styles and fonts are listed in update_plan.

## The loop

1. **Plan on the voice.** `get_transcript`, then pick the moments. For each, one line: what the viewer should get, its words (`from_word`, `to_word`), its placement, and its beats, hero first. Tell the creator the plan in a sentence or two and build unless they object.
2. **Write one scene** with `add_scene`: `id`, `placement`, the words, `html`, `css`, `js`, `uses`, `assets`. Start from the worked scene you read for it.
3. **Read the reply.** An error comes with its line in scene.js, the lines around it and a hint; send only what changes (the attempt waits as a draft, never in the edit). Then fix every ⚠︎ check: text too small, under the platform's buttons, caption or top bar, on the face, under the captions, fonts that aren't ReelCut's, everything on screen at once off a cut, a frozen hold. Then judge the contact sheet by eye: one focal point, big readable text, every frame a finished still, nothing that looks generated.
4. **Iterate one thing at a time** with numbers ("headline 120 px", "lands 0.1 s earlier"); `times: [2.1, 2.133, 2.166]` shows a moment frame by frame.
5. **Hand over** in a sentence; the creator watches it in ReelCut (`open_in_app`). Made something new that took real work? When they like it, ask once: "want to save this as '…'? next time it's one line." On yes: `add_scene {id, save_as, slots}`, the slots what changes next time, as written in the code.

## Taste, in brief

The guide has the numbers; these are the ones most often missed.

- Entrances ease out (`rc.tokens.ease.out`), exits ease in at 0.65× the time, moves across the screen ease in and out. No bounce on text, panels or numbers; up to 10% overshoot only on a small badge or word.
- Small things 0.15–0.3 s, text and cards 0.4 s, big panels 0.55–0.7 s. One hero move at a time; the rest follows 0.12–0.2 s later.
- Time every move from `rc.words`; a hit lands on its word or a frame early, never late.
- Must-read text 48 px or more on a 1080-wide frame, inside x 120–888, y 288–1248, off the face, out of the captions' band, 4.5:1 contrast.
- One accent, two type families from ReelCut's fonts, no purple gradients or glow. Hold still at least 60% of each beat; nothing idles.
- Only numbers, names and places the creator gave you.

## No footage

"Make a video explaining X" with nothing filmed: the scenes are the whole video, on a blank canvas.

1. **Plan the beats in seconds.** Write the script, then split it into beats of 2–6 s, each one idea with its words on screen ("0–3 s: the rocket on the pad, *How rockets reach space*"). Add them up: that's the length.
2. **Make the canvas that long first:** `import_video` with `name` and `canvas: {seconds, shape: "9:16" or "16:9", color}`. It's a silent video of one colour with no words, captions off. If the script changes length, call it again with `project` and the new `seconds`: everything keeps its time.
3. **Chain fullscreen scenes** back to back with `at` and `duration` (60 s at most each, each starting where the last ends), so no frame shows the bare canvas. Time every move in scene seconds: `rc.words` is empty.
4. **Text** outside the scenes: `add_overlay` with `at` and `seconds`.
5. **Sound:** music with `add_sound` (`music`, `bed` or `compose`) and an explicit `volume`, about 0.6, since there's no voice to duck under; effects with `at` on the hits, or `rc.cue` inside a scene.
6. **Check:** `preview_frames` at a moment in each beat; `export_video` once asked.

**A story told over pictures** (stills and a narration, a story or animated reference): not scenes written by hand but the built-in "story shot", one per shot on its words, with its joins, camera, surfaces and sounds named in slots: the reelcut skill's `references/story.md`. A narration file imports as a video of its words, so time those to words, not seconds.

## Around their AI clone or a character

A clip of the creator's AI clone (`my_voice` `clip`, see the reelcut skill's `references/clone.md`) is footage like any talking head: it's the speaker. Its words are exact, so time every move to them. The clip is 480p unless asked, so keep the clone small: `window` (size 0.3–0.4, the clone in a corner while the scene carries the point) or `split` (the clone in the lower half), with fullscreen cutaways between. A `window` or `split` the whole way, its scene changing on the beats, reads as made; the clone full screen for more than a few seconds shows its softness. Captions stay on, and the creator labels the post as AI.

A made-up character's clip (`my_voice` `clip` with `character`) is the same: the speaker while it talks. It's paid by the second, so it's on screen only for its lines; free fullscreen scenes carry everything else, and a dialogue cuts one clip per line.

## Copying a style

When the creator shares a video they like, measure it: `study_video` with its path (and `start`, `duration` for part of a long one). It returns the cuts, motion, every piece of text with its size, place and timing to the frame, the caption style, the palette, key frames per shot and a frame-by-frame strip of one entrance. Plan with those numbers, write the scene with the creator's own words and footage, then compare: `study_video` with the same path and `scene: "<id>"`. It sets the reference above your scene at the same moments and names the next thing to fix: timing first, then layout, type and colour. Three rounds at most, then show the creator.

Copy the style, never the assets: no traced frames, logos, illustrations, characters, on-screen words, music or sounds from the reference, and never name the result after another creator.

## Good to know

- A scene follows its words through any change to the cut, and renders again with their new times.
- Fullscreen, split and window scenes paint their own background; overlay, behind and caption scenes stay transparent. Keep the captions' band clear, or use `above_captions` or a caption scene on purpose.
- `slots: {"screen": "demo.mov"}` plays a video asset in a slot; `"speaker"` shows the creator.
- `add_scene` with only an `id` checks a scene again: its render's progress, the contact sheet and the checks. `remove: true` takes it out; undo in ReelCut brings it back.
- Scenes render on the Mac in seconds (heavy 3D in the background) and cost nothing.
- From Claude on the web or a phone, files on the Mac can't be read by path: the creator drops them into ReelCut.
