# Music and sound effects

## Studio sound

A voice the Mac's clean-up leaves thin or still noisy (hiss, hum, a street; not echo): `update_plan` `audio: {studio: true}` says the price and what's next. Offer it when they say so, never unasked.

## Music

A reel has one music layer:

- **The real trending song** (`add_sound` `song`: a `trending_sounds` id, or a TikTok or Instagram link): 1 credit, price first, kept in their sounds to reuse free. Which song, its drop and cutting to the beat: `references/songs.md`.
- **An original:** `music` (ReelCut's own tracks, by genre: `lofi`, `boom-bap`, `upbeat-pop`, `cinematic`, `piano`, `phonk` and more), `bed` (an original Versely made in a TikTok sound's vibe, never the song) or `compose` (below). Nothing to claim.
- **Their own track** (`path`): only music they have the rights to.
- **Room for a sound added when posting:** no music in the export, so nothing clashes. Say which sound and at what volume (5–15%).
- Music dips while someone talks and lifts in the gaps; in a reel nobody talks in, a song leads. A shorter track ends early; the reply says when.
- **Music already in the footage** (a finished reel, a game, a soundtrack): it keeps playing under anything added, and a layer's volume can't touch it. `update_plan` `audio: {video_volume: 0–1}` sets the video's own sound (0 is silent); replies say when it's loud where no one speaks.
- **Made to order** (`compose`, a brief: genre, mood, bpm, instruments; never a song or artist): an original instrumental by ElevenLabs, priced by length. When no free track fits; price first.

## House patterns

The sound of ReelCut's own reels, by name: `add_sound` `pattern` on a `word` (or `at`) expands to its built-in effects at the house levels (effects 6 dB or more under the voice, a hit on its word no more than 2 dB over it). Use these before hand-placing effects.

| `pattern` | When | What lands |
|---|---|---|
| `open` | the first key word (default: the first word) | a riser building into it, an impact and a sub drop on it |
| `reveal` | a result, the big number | a riser, a low hit and a sub drop on the word |
| `move` | a cut, a slide, a zoom (no word: every cut with a transition) | a whoosh 2–3 frames before the move ends, a different one each time |
| `list` | items named in turn: `{name: "list", words: [12, 18, 25]}` | a short hit on each, every fourth deeper |
| `type` | text typing on (`duration` its length) | typing, then a key press |
| `count` | a number counting up | ticks landing on it; a till for money |
| `breath` | just before the call to action | a downlifter into it, a soft thump |
| `close` | the end (default) | a cymbal |
| `story` | a whole story reel | the open and the close (story shots bring their own moves, cards and ticks) |

`move` and `close` placed by themselves stay on their joins and the end through recuts; placing them again replaces them. A move whose join is cut away goes silent (get_plan says so).

**Keep a design:** `add_sound` `save: "story sound"` keeps this reel's music and patterns among the creator's own sounds as `my:story-sound-…`; on the next video, `add_sound` `sound: "my:story-sound-…"` puts the music, the open, the moves and the close on it, and the reply names the patterns to place on its own words. Free.

## Sound effects

ReelCut has its own library of 220 meme sounds, editor effects, beds and real recordings. `get_plan` with `catalog: "sounds"` lists them all, with when each fits, after the creator's own: each `effect`, `sfx` and `compose` made is kept, free to reuse (`sound: "my:…"`). Check those first. Add one with `add_sound`: the `sound` and the `word` it lands on, where it stays when the cut changes. Build-ups (whoosh, riser, drum roll, countdown) start early so their peak hits the word.

| Moment | Sound |
|---|---|
| a reveal, the key word | `boom`, `impact`, `hit-low`, `braam` |
| a win, hype | `air-horn`, `applause`, `cheer` |
| a fail, a letdown | `sad-trombone`, `slide-fail`, `womp-womp`, `bonk` |
| right after a joke | `rimshot`, `laugh` |
| a joke that flops, an awkward pause | `crickets`, `awkward-outro` |
| a flex, a burn | `crowd-ooh`, `critical-hit` |
| something cute, a wholesome win | `crowd-aww`, `yay` |
| "wait, what?" before a twist | `record-scratch`, `dun-dun-dun`, `suspense` |
| chaos, a random punchline | `metal-clang`, `fart`, `explosion` |
| a zoom or move, a cut | `whoosh` (`-short`, `-long`, `-low`, `-high`), `swoosh` |
| building to the drop | `riser` (`-short`, `-long`), `drum-roll`, then `bass-drop` |
| text popping on, a tip landing | `pop`, `bloop`, `ding`, `success` |
| myth or fact, right or wrong | `wrong`, `correct`, `error` |
| money, a price, a sale | `cha-ching`, `coins`, `coin-jingle` |
| chat screens, texting skits | `message-pop`, `ping`, `phone-buzz` |
| cooking, unboxing, someone walking in | `chop`, `unwrap`, `door-open`, `footsteps` |
| a swear | `bleep`, with `duration` set to the word's length |

- **Few, on the beats.** A reel full of effects feels like noise, and one on the wrong word kills the joke.
- **Match the creator.** Memes, cartoon and 8-bit suit comedy, reactions, gaming and storytimes.
- **A sound the library lacks** (a dog barking, a train): `effect` composes simple ones in code, free (`guide: true`); `sfx`, a brief, has ElevenLabs make any other, on credits, price first: `duration` 0.5–30 s (default 3), `loop: true` for a background that repeats.
- **Exact viral sounds:** a song (one like "oh no no no") goes in with `add_sound` `song`, its id or link, as the reel's music. A voice line ("bruh", "emotional damage") or a show's or a game's sound doesn't: when one is the joke, tell the creator which one to add in TikTok or Instagram when posting and the second it lands on, read from `get_plan`. Asking `add_sound` for one gives that second too. If an original here does the same job (`boom` for the "vine boom", `metal-clang` for the falling pipe), offer it as well.
