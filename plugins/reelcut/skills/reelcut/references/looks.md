# Whole-clip skills by name

A whole-clip skill is a finished edit in one call: `update_plan {recipe: "billboard", summary}`. `recipe: "?"` lists the shelf (theirs too, `references/skill-link.md`), each with what it suits: pick the one that fits the talk, or the one they name.

## When

- Every talking clip (one face, one thought, 15–60 s) gets the one that fits, unasked: it's the edit's finishing pass. Or the one they name.
- Not for a story over pictures (`references/story.md`), gameplay, a reel to copy (`references/remake.md`) or a trim.
- A long video: send the one thought's words as `segments` in the same call; the skill cuts inside them.

First fix words it heard wrong (the reply lists ones that sound like a term said clearly): update_plan captions word_edits.

## What it does

One call, every part an ordinary part of the edit:
- cut: pauses, retakes, a warm-up, a sign-off and the other side's "okay"s go; it opens on the strongest line
- `reframe.headroom`: room made above for the word behind the head
- its caption style: the line's figure, name or term big behind the head; in quiet stretches the word said hardest
- `look-anim-…`: the catalogue's animation where the words call for one (a number, a list, a length), filled from what's said
- cards `look-card-…`: a phrase said together; `look-echo-…`: the strongest words again, as the skill's echo
- hook text from the opening line when there's none
- pictures `look-pic-…`: the reply lists open slots (4 s+ with nothing on) and their words: for one you want, pick a concrete thing the words are about (never a figure of speech: "in my heart"), search it (add_overlay pictures, credits first), then `recipe {name, pictures: [{word, at: <slot start>, id}]}`
- punch-ins and gold words until no stretch is long with nothing on; the reply prints the longest left
- joins travel between sentences; a sound design and a bed under the voice

Fields in the same call win: `reframe {headroom: false}`, `look {pop: 0.6}`, `captions {position: "upper"}`.

## Check, then say

Read the reply: rewrite a card that doesn't read as something a person would say. Then `preview_frames` at the times it lists: fix a covered face, overlap or words you can't read, and say in two or three lines what's on and what was left out. Its last line names the other finished skills that suit this clip: offer them in a line; switching is the same call with the other name.

You can't watch motion or hear the mix: ask them to watch it once with sound.

## Changing a part in plain words

- "less room above my head": `reframe {headroom: 0.22}`; none: `false`
- a card's words: `add_scene {id: "look-card-2", slots: {title: "*1977*", kicker: "India"}}`; no card: `remove: true`
- the big word on a page: `captions {key_words: [57]}` (word numbers; replaces the list)
- a card's sound: `add_scene {id, cues: 0.5}` (0 mutes); a pattern sound: `update_plan sounds [{id, volume | remove}]`
