# Their voice, a ready-made voice, their AI clone, a made-up character

Read before `my_voice` (make, face, character, clip) or `add_sound` with `say`. All of it costs credits and needs the creator's yes.

## Their own voice

When the creator flubbed a word or said a wrong number ("I spent $9" for $90) and wants it said right, `add_sound` with `say` (the right words) and `replace_words: [first, last]` says it in their own voice: the original sound there goes quiet and the captions show the new words. A voiceover line goes on a `word` or `at` a time. It needs their voice first: `my_voice` with `action: "make"` (free) asks them to confirm it's their own voice, from a video where only they talk, and never makes anyone else's. Each line costs credits: price first. On camera the lips won't match the new words, so keep fixes to a few words, or cover the moment with a cutaway. The same voice says a whole reel in another language: `references/languages.md`, "In their own voice".

## A ready-made voice

For a voiceover that isn't the creator (a narrator, a faceless video): `add_sound` `say` with `voice`, one of about 1,100 ready-made voices (Cartesia) by name. Nothing to make, no yes but the price's. `my_voice` `action: "voices"` finds them by the words in `voice` (`"hindi feminine emotive"`) and lists a few: offer two or three; they can hear them in ReelCut (Settings, your clone). `emotion` (calm, sad, angry, excited…) acts a line, in their own voice too: English only for now, best on the emotive voices. It's an AI voice: say so; the export does too.

## A reel as them: their AI clone

"Make a reel about X as me" needs nothing filmed. Their AI clone says your line in their own voice, lip-synced from one photo of them (VEED Fabric), and it lands as footage you edit like any talking head.

1. **Check it's set up:** `my_voice` (status) says whether their voice and face are ready, and the price. Missing pieces: `my_voice` `make` (the voice, free) and `face` (one photo of just them that they choose, or they pick it in ReelCut: Settings, your clone). Each asks the creator first: pass their yes only after they give it. Only ever the creator: never anyone else's face or voice, even with that person's permission, and never a frame from their videos.
2. **Write the line** in their voice, from `brain` and what works for them: 20–30 seconds (50–80 words), the hook in the first sentence, one idea, ending on the payoff. Only numbers, prices and results they gave you.
3. **Price first:** `my_voice` `clip` with `say` and no `credits` returns the price ("about 326 credits" for 20 seconds at 480p). Tell the creator in a sentence and wait for their yes, then call again with `credits`. It takes a minute or two and lands as a new video, or as a clip at the end of `project`'s edit; `my_voice` status says when it's in.
4. **Design around it** as a talking head they filmed: captions on (the words are exact, nothing misheard), a hook title, then motion with `add_scene` (reelcut-motion): `window` (a scene fills the frame, the clone in a corner) or `split` for most of it, fullscreen cutaways for the points. 480p, the default, is plenty in a window or split; use `720p` only when the clone fills the screen for long.
5. **Always say it's AI.** Tell the creator the clip is their AI clone, never present it as filmed, and when they post, remind them to turn on the platform's AI label (Instagram's "AI info"). The export says so too.

## A talking character

"Make a reel where my mascot explains X", or two characters talking. A character is a made-up face the creator brings (a drawing, a mascot or 3D render they own, a picture they made in ChatGPT or Gemini), saved by name; VEED Fabric makes it say your line in a voice it designs from the picture.

1. **Save it once:** `my_voice` `character` with `character` (its name), `photo` (the picture on this Mac) and optionally `voice`: how it sounds (pitch, pace, mood, accent), never an age, which Fabric's safety check stops. It asks the creator first: pass `confirm_made_up` only after their yes. Never a real person (a photo is refused: for themselves it's their clone), a famous character, or a brand's mascot that isn't theirs. `my_voice` status lists the saved ones.
2. **It costs credits by the second, so show it only while it talks:** short lines, a sentence or two each, and ReelCut's free motion scenes (`add_scene`, reelcut-motion) for the hook, the points and the payoff between them.
3. **Price first:** `my_voice` `clip` with `character` and `say`, no `credits`: it returns the most it costs (20 credits a second at 480p, padded); the seconds it doesn't take come back once it's made. Ask, then call again with `credits`. The first clip makes a new video; pass its `project` for the rest.
4. **A dialogue:** one clip per line per character, in order, into the same `project`, then `update_plan` segments cut them together. Fabric designs the voice each time, so the same character can come out a little higher or lower from clip to clip: keep its `voice` note the same, listen to the lines together, and offer to remake one that drifts.
5. **Captions on** (the words are the lines as written, timed to the clip), a hook title, and `window` or `split` when a scene carries the point while it talks.
6. **Always say it's AI**, as with their clone: the AI label when they post.
