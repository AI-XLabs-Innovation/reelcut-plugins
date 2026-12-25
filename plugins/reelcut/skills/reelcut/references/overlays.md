# Text and pictures over the video

Captions show what's said; an overlay shows what matters: the number, the name, the product. A few well-timed ones make an edit look made by an editor rather than auto-captioned. Too many turn it into a slideshow and pull eyes off the face. Add them with `add_overlay` once the plan is written:

| Kind | For | Example |
|---|---|---|
| `stat` | a number the reel turns on; a single number counts up to itself | `"$400,000"`, `detail: "less payroll a year"`; `"23 → *10*"` |
| `lower-third` | naming the speaker, a guest or the topic as it starts | `"*10 AI* systems"`, `detail: "less payroll. more output."` |
| `text` | the one claim or question worth pausing on | `"Stop *discounting*"` |
| `image` | a logo, screenshot or product shot, from a file on the creator's Mac | `image: "~/Desktop/logo.png"`, `size: 0.5` |

```json
{"overlays": [
  {"kind": "stat", "text": "$400,000", "detail": "less payroll a year", "word": 29, "until_word": 36},
  {"kind": "lower-third", "text": "*10 AI* systems", "detail": "less payroll. more output.", "word": 61, "until_word": 66}
]}
```

- **Tie each one to its words.** `word` is where it appears and `until_word` the last word it stays for, so it moves with every later cut. Use `at` and `seconds` only for footage without speech.
- **Say it shorter than the speaker does.** "We're paying four hundred thousand dollars less a year" becomes `$400,000` / `less payroll a year`. An overlay that repeats the caption adds nothing.
- **Few, and one at a time.** Two or three in a 30-second reel, 2–4 seconds each, on the moments the reel turns on. Add them without being asked when a number or name carries the reel, and mention them in the hand-over so the creator knows they can drop them.
- **Keep clear of the hook and captions.** The default places already avoid the captions. The hook text holds the top for its first seconds, so start a `text` card after it or place it `center`. `add_overlay` and `update_plan` warn (⚠︎) when overlays cover the hook, the captions or each other.
- **Colour:** `*stars*` colour a word in the captions' highlight, so everything matches. Set `accent` only for a brand colour.
- **Video over the words** (a cutaway to a clip): `references/broll.md`.
- **Pictures:** ask the creator for the file rather than finding one online; they know which logo is current and which pictures they're allowed to use. ReelCut copies it into the project.
- **Their own pictures, free:** every picture put in one of their videos (a Pinterest pick, a file from their Mac) is kept on their Mac. `get_plan` `catalog: "yours"` lists them, each with an id (`my:…`) that works wherever a picture goes: `image` here, a background, a scene's `{name, picture}`, a story shot's `picture`. No search, no credits; a Pinterest one keeps its credit. Look there before a paid search (`pictures` names the close ones first).
- **Change or remove** one with `update_plan`: `overlays: [{"id": "fd4f2063", "text": "$450,000"}]` or `{"id": …, "remove": true}`. `get_plan` lists each with its times, and says "not showing" when its words were cut. Check one with `preview_frames` at its time.

## Hand-drawn marks, labels and stickers

The hand-made layer aesthetic creators use: a circle on the number, an arrow at the speaker, sparkles round a face, a pill label, a book or product card, a list's words floating beside the head.

| Kind | For | Example |
|---|---|---|
| `mark` | something said or shown | `{"kind": "mark", "shape": "circle", "target": "word:65"}` |
| `label` | context, written small | `{"kind": "label", "text": "*unsponsored*", "word": 3, "accent": "blue"}` |
| `image` + `frame` | a book, product or screenshot they mention | `{"kind": "image", "image": "<path>", "frame": "print", "place": "top-left", "word": 19, "until_word": 27}` |
| `keywords` | a list, each item as it's said | `{"kind": "keywords", "items": [{"text": "letters", "word": 120}, {"text": "emails", "word": 123}]}` |
| `emoji` | one emoji sticker | `{"kind": "emoji", "text": "💰", "word": 40, "place": "top-right"}` |

- **Name the target; don't estimate coordinates.** `word:<n>` circles that caption word; `text:<as written on screen>` finds it in the footage (a price on a receipt, a number on a slide) and follows it; `face`; `object:<thing>`; `point:x,y` only when nothing else fits. The reply says what was found and where, or that nothing was; then say so, or try another target. Check with `preview_frames`.
- **Shapes:** `circle`, `underline`, `box`, `highlight`, `strike` and `bracket` annotate; `arrow`, `sparkle` and `star` go to the face unless given a target; `scribble` is a flourish. Marks draw on, then wobble like hand-drawn animation; `boil: false` keeps them still.
- **One at a time for beginners**, and only where it means something. Warnings flag two at once, sparkles under the hook text, and a mark on a caption line that's gone in a blink.
- **Labels and keywords** sit in the empty space beside the face by default. A label's `*stars*` show as typed. Keywords read best as three to five items of one or two words.
- **Colour:** the reel's accent, or `accent` as a hex or `blue`, `pink`, `yellow`, `lime`, `orange`, `red`, `purple`, `green`, `cream`, `white`, `black`.
- **Emoji** in captions and stickers are drawn from ReelCut's own set (Microsoft's Fluent emoji), so they're safe to post; one it lacks shows in the Mac's font, and the warnings say which.
- **A line round the person** (`kind: "outline"`): read `references/outline.md`.
- **Stickers** (`{"kind": "sticker", "text": "fluent3d/mind-blown"}`; `get_plan catalog: "stickers"` lists them, a plain word takes the closest): `fluent3d` 3D emoji or `emotes` bubbles to react beside the face, `3dicons` a glossy object for the point (gift, money), `doodle` for notebook looks, `phosphor` icons (`-fill`) for tips. One to three a reel, never two at once.
