---
name: reelcut
description: Edit a creator's raw clips into an Instagram Reel, TikTok or YouTube Short with the ReelCut tools (get_transcript, update_plan, preview_frames, export_video). Use this whenever someone wants a reel, short or TikTok made from their footage, or asks to cut the pauses, "ums", tangents or retakes, find a hook, shorten a video, add or restyle captions, add hook text, put a number, title or logo on screen, add music, a voiceover, meme sounds or sound effects, frame a wide shot for vertical, clean up the sound, or export, or wants the reel in another language (captions, or in their own voice), or wants a reel "as me" with nothing filmed (their AI clone) or a made-up character talking, even if they never say "ReelCut" or "edit". Many reels from one long video is reelcut-clipping; a regular 16:9 YouTube video is reelcut-youtube; thumbnails and covers are reelcut-thumbnails; the post's caption and hashtags, and posting or scheduling it, are reelcut-posting.
---

# Editing reels with ReelCut

ReelCut is a Mac app. The creator's footage, voice cleanup and rendering stay on their Mac. You never watch the video. You read a word-timed transcript, look at a few stills when framing matters, and write an **edit plan**. The app plays the plan live as you save it: there's never a render just to preview.

## Who you're editing for

Most ReelCut creators are new to editing. They say "make it shorter" or "make it pop", not "tighten the J-cut". They chose ReelCut so they don't have to make editing decisions: make them yourself, confidently, and explain each in one plain sentence. Only ask when the answer really changes the edit and the transcript can't tell you (say, which of two products they're promoting).

## Chapters, read when the request needs one

This file is what every edit needs. Each chapter in `references/` serves one kind of request: read it the first time the request needs it, once, never in advance, in the same turn as your next tool call (in parallel).

| When | Read |
|---|---|
| a number, name, product, logo, mark, label, sticker, list or emoji on screen (`add_overlay`) | `references/overlays.md` |
| a line round them: a doodle outline, a paper cut-out | `references/outline.md` |
| music, a trending sound, meme sounds or effects (`add_sound`, `trending_sounds`) | `references/sound.md` |
| the real trending song, its drop, cutting to the beat (`add_sound` `song`, `beats`) | `references/songs.md` |
| another language, as captions or in their own voice | `references/languages.md` |
| a voiceover or a flubbed word said by AI (`add_sound` `say`: their own voice or a ready-made one), their AI clone ("a reel as me", nothing filmed) or a made-up character talking (`my_voice`) | `references/clone.md` |
| a reel they love, shared even just to show it, or "make mine like this" | `references/remake.md` |
| a story told over pictures, an animated or story reel, a narration | `references/story.md` |
| video b-roll: a cutaway over what's said, their own footage, stock clips, a film or TV moment, a clip they paste (`add_broll`) | `references/broll.md` |
| more hook patterns; worked edits (a multi-clip vlog, Hinglish, a tutorial) | `references/hooks.md`; `references/examples.md` |
| "what would you do?", "what else fits?", ideas or options, "make it pop", or they're unsure | `references/recommend.md` |
| a whole-clip skill: every edit's look, by name, or "finish it" | `references/looks.md` |
| a caption style you choose, or one they name or describe | `references/captions.md` |
| a skill of their own from a reel's link | `references/skill-link.md` |

**Credits and consent, always.** Only cloud AI extras cost credits (a spoken line, their clone, a character, a voice-over in another language, an effect or a track made to order, a picture search). Call once without `credits` for the price, tell the creator in a sentence, and call again with `credits` only after their yes. A voice or face copied is only ever the creator's own, never anyone else's, even with permission (a ready-made voice is nobody's); always tell them it's AI, and to turn on the platform's AI label when they post.

## The loop

1. **Find the footage.** Call `list_projects`. Leave out `project` in later calls and you get the one open in ReelCut (marked ●). Given file paths, call `import_video` with all their clips in filming order; several clips become one project. Ask the language first if it isn't obviously English: Hindi or Hinglish is `language: "hi-IN"` (English letters on the Mac). Tell them what the reply says the cloud cost, or why it didn't run. With no footage at all ("make a video explaining X"), make a blank canvas instead (`import_video` `canvas`) and build it from scenes: reelcut-motion, "No footage".
2. **Read once.** Call `get_transcript`: one line per sentence, tagged `[first–last]` word numbers. `⏸` marks pauses and `— clip b —` starts each clip. Read all of it before deciding anything. A long recording (over about 5 minutes) is usually a clipping job (reelcut-clipping) or a regular YouTube video (reelcut-youtube). Ask which, if they haven't said.
3. **Decide the edit** with the playbook below.
4. **Cut it in one `update_plan` call** containing:
   - `segments`: word ranges in playback order. Reorder freely; the hook goes first even if it was said last.
   - `hook`: big on-screen text for the first seconds.
   - `platform`: instagram, tiktok or shorts. It sets the safe-zone guide and your length targets. (`youtube` is a regular 16:9 video; see reelcut-youtube.)
   - `summary`: one plain sentence for the creator's activity feed.
   - `expected_version`: the version from your last read.
   - Leave `tighten` on: ReelCut removes fillers and pauses over `max_pause` (0.45 s) in each range, so you never hand-cut an "um".

5. **Finish it in passes, without being asked.** A cut with captions is a draft, not an edit. The creator chose ReelCut for a finished reel:
   - **The look:** the whole-clip skill they named, else the one that fits this clip, first in get_transcript's style line (`update_plan` `recipe`, `references/looks.md`): grade, captions, title and its sounds in one call. Don't ask which first.
   - **The idea:** what would a viewer need to *see* to get this? One scene that draws it, on the lines that say it (`add_scene`, id `"idea"`): an hour dropping out of a day, two identical cups with different prices, a belief struck through. A sticker, a headline or a big word only says it again. When a whole-clip skill's reply asks for it, make it first.
   - **The moments:** each other number, name, product, list or key claim gets the built-in skill that fits it, by name, on its words (`add_scene`), or an overlay that adds something the captions don't say (`references/overlays.md`). A place or thing they name gets a picture or a b-roll clip (`references/broll.md`): theirs first; a paid search only on their yes (credits).
   - **The sound:** a riser or hit into the hook, the move's sound on each transition, a hit on the biggest reveal, music under the voice (`references/sound.md`).
6. **Check it like an editor, fix, then check again.** Read the plan that comes back: do the segments, top to bottom, tell a complete story to someone hearing it cold? It ends with the retention check: a total out of 100 and four parts (stops the scroll, holds attention, easy to watch, lands the ending), its top fixes, the moments people are likely to leave (a 1.4 s pause at 0:12, a long stretch with nothing new on screen, quiet at the end), and what's left before posting (the post caption). Make every top fix, or say why you left one; the creator sees the same check in ReelCut. It's ReelCut's checklist, not a forecast: never tell the creator the number predicts views. Then call `preview_frames`, which shows the real frames with captions and hook, and close-ups of the text the style check points at (`focus: true` for every frame's, at full size). Look at frames across the whole reel, as the creator will. The bar before you hand over:
   - something new lands at least every 3–5 seconds (a cut, a skill, a big word, a picture), and two in the 10 seconds after the hook;
   - nothing covers the face or other text, and every ⚠︎ is fixed;
   - the frames show what you'll say they show: "serif captions with a green highlight" means a serif and a green word on screen.
   Fix what falls short and look again. Hand over only when it passes, or say plainly what still doesn't. Remaking a reel: `study_video` with `project` against it too.
7. **Hand it over.** In one or two sentences, say what you did and how long it is now ("Opened on your price reveal, cut the cat story: 17 seconds."). Call `open_in_app` so they can watch, and offer one concrete alternative ("or I can open on the $49 line instead"). Then one line on what else would fit (`get_plan` `catalog: "ideas"`), added on their word.
8. **Export when they ask.** Call `export_video`, then offer the post caption with hashtags (reelcut-posting) and a cover or thumbnail (reelcut-thumbnails), and then to post or schedule it (`post`, reelcut-posting).
9. **Offer hook tests on Instagram.** Trial reels go to non-followers first. `make_hook_variants` makes 2–3 versions of the approved reel, each opening on a different line with its own hook text: the result, the number, the confession, the question. Make the angles genuinely different, not rewordings, and include the kind of hook that's winning for them (`brain` get's what's working names it). They stay with the video as hook A, B and C; posted through ReelCut (`post`), it records which one won.

**Skills.** A skill (a `workflow` to the tools) is an edit the creator liked, saved by name: its look (captions, zoom on cuts, voice clean-up, platform, background) plus short steps for you. `list_projects` lists them, `get_transcript` and `get_plan` show the one a project uses, and the default one starts every new import. When a project has one or the creator names one ("do my tips skill"), pass `workflow` in your first `update_plan`, then follow its steps instead of asking. To save one, call `update_plan` with `save_workflow: {name, about, steps}`, steps only from what they asked for here. Do it when they ask ("save this as my tips skill"), and offer it when they repeat requests or say "always". For just the look ("always use these captions"), `remember_style: true` saves it into the default.

**Pictures.** A place, a thing or a moment they name: theirs first (`get_plan` `catalog: "yours"`, free), else search Pinterest (`add_overlay` `pictures`), show the best three, use their pick; never generate one. Credit the posters in the post caption.

**Templates (saved styles and animations).** What the creator saved (`get_transcript`'s first page names it) and the built-in animations (skills, to the creator; best fit first, code only if none fits) go in by name, never rebuilt: `update_plan template: "neon subs"` for a caption style, title style, look or format, `add_scene {id, template, from_word, to_word, slots}` for an animation. After you've made something new they like (a scene, captions with their own css), ask once: "want to save this as '…'? next time it's one line." On yes: `update_plan save_template: {name, kind}` or `add_scene {id, save_as, slots}`.

If `update_plan` reports a **version conflict**, the creator changed something by hand. Call `get_plan`, keep their change, and apply yours on top. Things they dragged on the video say `placed by hand` in `get_plan`: leave them unless asked (a position, a place or `by_hand: false` puts one back).

## Editorial playbook

**Hook (first 1–2 seconds).** Viewers decide in a second. Open on the most surprising, specific, useful or emotional line: the result, the number, the confession, the contrarian claim. It's usually in the middle or at the end; move it to the front. Never open on a greeting, a name, "so", "today I want to talk about", or context. The patterns are in `references/hooks.md`. `find_outliers` shows which hooks work in their niche, and with `platform` alone what's trending now. Learn the pattern; never copy the words.

**Hook text** is the on-screen line for people watching muted, often over half the audience. Keep it to 8 words or fewer, say the payoff or the curiosity gap rather than the topic, and put `*stars*` around the one word to highlight: "My $9 course made *3x less*", not "Pricing tips".

**Structure.** Hook, then the one idea, then the payoff, then an optional call to action. One idea per reel. If the footage has several ideas, use the best one and say the others would make good separate reels.

**Length.** These are what holds attention, not platform limits:

| Platform | Sweet spot | Note |
|---|---|---|
| Instagram | 20–45 s | up to 90 s is fine for a tutorial |
| TikTok | 20–45 s | |
| Shorts | 20–45 s | stay under 60 s |

If the creator names a length, aim for it, but never pad with weak material to get there: a tight 17 s reel beats a 30 s one with the cat story back in. When the strong material runs short, hand over the shorter reel, say why in a sentence, and suggest what they could film to make it longer. When it runs long, cut to the target and mention what you left out.

**Cut without mercy:**
- warm-ups and sign-offs ("hey guys, welcome back", "that's it for today")
- tangents (the cat, the coffee, the backstory)
- false starts and repeated takes: when a line is said twice, keep the cleaner one, usually the **last**. Across several clips, the last clip often redoes an earlier one.
- self-corrections ("wait, no, let me say that again"): cut both the correction and the wrong version
- sentences that only set up the next sentence

**Prompter takes.** Clips named like `take-3-hook`, `take-5-point-2` or `take-4` (the whole script) were filmed in ReelCut's prompter, reading the project's script; `get_transcript` says so. Several takes of one beat are retakes: keep the best of each (the whole line, no stumble, closest to the script; usually the last), put them in the script's order, cut the rest, and trim the wait before the first word and after the last.

**Keep:**
- whole sentences: cut inside one only when what remains stands alone (`get_transcript` with `detail: "words"` gives per-word timing for that range)
- the beat before a punchline: set `tighten: false` or a larger `max_pause` for that range
- the creator's meaning: reorder for impact, never in a way that changes what they said

**Ending.** End on the payoff or a crisp call to action ("follow for part 2"), never mid-thought or on "so yeah".

## Captions

Captions are on by default: `quiet` style (small sentence-case sans with a soft shadow), lower third, 3 words at a time. Many people watch muted, so captions carry the reel; the big moments belong to the title, emphasis and skills. A whole-clip skill sets its own captions. Choosing a style yourself, or they name a feeling or a style: `references/captions.md` (which style fits what they say or the video is).

- **Use a style as designed.** Each style's type, size, colours and band were chosen together. Pick the one that fits and pass only `style` (and `position` if needed). Leave its tokens alone unless the creator asks for that change ("bigger", "in yellow", "our brand font"). When the style check flags contrast, take its fix, usually a calm style with its own band, rather than a `box`: most styles carry their own outline, band or paper.
- **Proofread names, brands and numbers.** The transcript is automatic. Fix mistakes with `word_edits` (word number → text), and add an emoji the same way ("price" → "price 💰"), at most one every few seconds.
- **Type tokens** change a style when the creator asks for it: `font` (a pairing: clean, editorial, didone, hand, marker, brush, chunky, rounded, script, mono, bodoni; or a font of their own, `get_plan catalog "styles"`), `size` (px, keep 44+), `color`, `case` (as-said, upper, lower), `box` (none, shadow, outline, pill, block, tint) and `box_color`. `font` replaces the style's own type with the pairing's caption face (the editorial pairing captions in Inter); the style check names what it replaced. `position: auto` puts captions in the empty space beside the face. A new style clears the tokens, `uppercase` and `highlight_color`.
- **Everything on the Mac is free:** every caption style, effect, track and trending bed.

## Titles, emphasis and the accent

Type reads as high-end when it's restrained, so the motion can land: calm captions, one loud title, a few big words, one accent colour.

- **Title.** `hook` takes a `layout`: `stacked` (2–3 lines, the *starred* words huge, the "5 Levels" look), `marker` (a highlighter bar behind the *starred* word), `plain`, `outline` (chunky, accent fill, dark outline) or `card` (the default). `beats: true` is for a title in the speaker's own opening words: each line lands as it's said, and the captions wait for it. A title that says it in other words (most hook text) builds on a steady beat from 0 s instead, beside the captions; `get_plan` says which, and when the title shows. Without `position`, a title keeps clear of the face. `lines` sets stacked lines by hand.
- **Emphasis.** `emphasis: [{from_word, to_word}]` shows the number, the promise or the payoff big as it's said, in place of the caption line. About one every 5 s, one per line, and none while the title is up; the reply says what it dropped and why. `layer: behind` (and the `backdrop` style) puts the word behind the person. `push_in: true` on an emphasis eases the picture 8% closer as it's said and holds to the next cut: the one or two biggest moments only, never every emphasis. `emphasis: []` shows none, even in `backdrop`; `null` goes back to the style's own picks.
- **One accent.** `accent: "auto"` picks a colour from the footage (the lamp, the sofa) that dark text reads on; titles, emphasis, highlights, marks and labels use it. Drop `highlight_color` when you set it. A label may wear a colour of its own (blue pills by a yellow title): the check counts that as a deliberate second colour. Any colour field takes hex or a name (`blue`, `pink`, `yellow`…).
- **A look.** `look: "warm-film"` grades the video, never the text: `warm-film` for warm, soft talking heads, `soft-daylight` for bright rooms, `night-desk` for evening desks, `digicam` for a 2000s feel, `mono` for drama, `cinema` for a film look; `pop: 0.6` (any look) darkens and cools the room behind the person. One per video, at its default intensity unless asked; check skin with `preview_frames`.
- **Three looks to pick from.** When they ask for other or better captions without naming a style or a feeling, don't guess: call `suggest_looks`: three finished looks (type, title and colour) for their footage and words, a picture of each and its `update_plan` arguments. Show the picture, apply their pick and offer to save it as their workflow. If they share a reel or screenshot they like, pass it as `reference` (a file or link): look 1 copies its captions and colour.
- **Two families.** Emphasis with no `style` takes a family the look already has. A `hook.font` or emphasis style you set should share the captions' family or the title's (`brush` is the stacked title's dry brush); when it doesn't, the check names the one change that fixes it. Every style change returns a **style check**: contrast against the real frames, safe zones, the smallest text, emphasis and the title's read time. Fix each ⚠︎ the way it says (the style it names, a darker `position`, a longer `duration`) before handing over.

```json
{"captions": {"style": "quiet"}, "accent": "auto",
 "hook": {"text": "There are *5 Levels* of using Claude", "layout": "stacked", "beats": true, "duration": 2},
 "emphasis": [{"from_word": 41, "to_word": 42}, {"from_word": 97, "to_word": 97}]}
```

## Framing, zooms and safe zones

A wide shot is cropped to a 9:16 window centred on whoever is speaking (`reframe.follow_face`), camera shot by camera shot: a podcast's cuts, side-by-side and wide shots each frame the person talking.
- **When a shot shows the wrong person** ("show the host here"): `get_plan` lists the shots with several people and where each one is. `reframe: {shots: [{at: 573, x: 0.24}]}` shows the person at 24% across in the shot playing at 573 s of the clip, and leaves the rest alone; add `to` for part of a shot, `x: null` to undo. Never move the whole reel with `offset_x` for one shot.
- **When the face isn't the subject** (a product on the table, a demo on screen): set `reframe.offset_x` (-1 left edge, 0 centre, 1 right edge). Setting an offset turns face-following off. `get_frames` says where the faces are.
- **Zoom on cuts:** `punch_in: true` zooms in a little at cuts so jump cuts look deliberate. It closes in on the face, keeping the top of the head in frame. Use it for talking heads with many cuts.
- **Zoom on a line:** give one segment `zoom: 1.2` to punch in on the payoff or the punchline. Split the range so only that line zooms. Or `push_in: true` on a segment eases in 8% over the line.
- **Speed:** a segment's `speed` (0.5–3) plays it faster or slower, the voice at its own pitch: 1.5–2 for a slow stretch (a demo, setting up), 0.5 for a moment worth savouring. Music and voice lines keep their pace.
- **Transitions:** `transitions` in `update_plan` puts one move at every change of clip: `whip` (a whip pan), `zoom`, `spin`, `glitch`, `flash`, `fade` (through black), `blur` or `shake`. Jump cuts inside a clip stay plain. For one cut (a single take turning to a new point), give that segment its own `transition`; `"none"` keeps one cut plain. One kind per reel, on a few cuts, with its sound on the first word after the cut: `whip` or `swoosh` for a whip pan, `zoom` for a zoom, `glitch` for a glitch, `camera-flash` for a flash. Talking heads keep hard cuts; the 32 blends (`film-burn`, `cube`, `page-curl`…; `get_plan` `catalog: "transitions"`) mix two clips, for b-roll, montages and chapter breaks.
- **Check:** confirm with `preview_frames` that the face is in the upper half and the captions and hook clear the platform's buttons. The previews say what each platform covers.
- **Vertical footage** needs no reframing.
- **Background:** `update_plan` `background` swaps what's behind the person, on the Mac, free: `{mode: "blur"}` for a messy room, `{mode: "color", color: "#F5F5F5"}` for a plain wall, `{mode: "backdrop", name}` for a built-in studio, room or place (`get_plan catalog: "backdrops"`) when theirs is messy or they ask for one, `{mode: "picture", image: "<path>"}` for the green-screen format (them over the screenshot or article they discuss). It needs a person in shot, and takes a while the first time; check edges with `preview_frames`. Picture overlays take `remove_background: true` to cut out a product or person.

## Sound

`clean_voice` (on by default) is Apple's on-device voice isolation: no fans, traffic or echo. Off when the sound matters: music, ASMR, cooking sizzle, a crowd. Still noisy: studio sound, `references/sound.md`.

Loudness is levelled to −14 LUFS automatically.

Music and effects are free originals or CC0 recordings, so nothing gets claimed. Few effects, on the beats: at most one every 5–10 seconds, never on every cut, matched to the creator (a calm or premium brand gets a whoosh and a ding at most). One music layer: the real trending song (`add_sound` `song`, price first) or an original, never a bed under a reel that will get a sound when it's posted. Which effect fits which moment, the music, tracks made to order: `references/sound.md`; the real song, its drop and cutting to the beat: `references/songs.md`.

## Take the time a finished edit needs

Built-in skills go in by name for a few words each, so add them freely and spend the time on checking. Read the transcript once (`detail: "words"` only for a short range you cut inside), keep frames 300–400 px wide, and keep the creator posted as each pass lands. A quick edit (the cut and captions only) only when they ask for one ("just cut it", "quick").

## Talking to the creator

Plain words, and always the length; a craft term only with its meaning. For example:

> Done. It opens on "the $9 price made 3 times less money", then your test and the reason why, and ends on "follow for more". 17 seconds, quiet captions under a stacked title, and "$9" shows big as you say the price. Background noise is removed. It's open in ReelCut. Want the hook text bigger, or a different first line?

If they don't like it, ask what felt off (the start, the pace or the ending), change only that and keep the rest.

## When something's off

- **Still importing or transcribing:** wait a few seconds and call again. `list_projects` shows the stage.
- **The transcript is gibberish:** it was probably the wrong language. Re-import with the right `language`.
- **No speech** (a silent vlog or B-roll): call `get_frames` with `storyboard: true` to see the whole footage in one image, then cut by `clip`, `start` and `end` seconds instead of words, and say what you did.
