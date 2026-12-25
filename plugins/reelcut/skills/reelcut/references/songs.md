# The real song, and cutting to the beat

## Which one

- **The real song wins** when the reel rides a trend people know by its sound: a meme format built on it, a lip-sync, a dance, a POV or transition trend, the song everyone in the niche uses this week.
- **An original wins** for a business or brand account, evergreen teaching, a talking head where music is only a bed under the words, or a creator who wants no risk. Offer `bed` when they like a song's feel but can't use it.
- **Business accounts:** TikTok marks songs `cleared for business` or `not cleared for business`; offer cleared ones first. Instagram doesn't say. When a song isn't cleared (or is Instagram's), the reply carries one line: a real song can get a post muted, mostly on business accounts. Pass it on once, in those words. Never refuse, never lecture.

## Picking from the list

`trending_sounds` lists both platforms (shorter), or one with `platform`. Each sound has the id `song` takes (`tt:…`, `ig:…`); a pasted TikTok sound, TikTok video or Instagram reel link works too.

- **Niche first:** pass the creator's `niche` (TikTok's list is tagged; with none, the reply names theirs from the brain). Instagram's isn't by niche: pick by mood.
- **Rising beats big:** TikTok's `+N a week`, Instagram's `trending ↗` and many reels this week beat a huge total that has peaked.
- **Fit the edit:** fast cuts and lists want 110–140 bpm, stories and talking heads 70–100. The mood matches the hook: tense for a reveal, warm for a story, bright for a tip.
- Show the best two or three by number, with why; use their pick. The price comes first: add it on their yes (`credits`).
- **A pasted reel** gives its song's own file, or failing that the reel's own sound: the song as heard there, with anything else in it, only as long as the reel. Say which. A song Instagram has muted in the creator's country can't be taken there: nothing is charged; offer another.

## Cutting to it

1. **Land the drop** where the reel turns: `beats: "drop"` with the `word` of the hook's payoff (often 1–3 s in) or of the first cut after the hook. Put it on the same `add_sound` call as the song, or call `add_sound` `beats: "drop"` with the word for music already in. The music starts as early as that needs and follows the word through recuts. Never a drop mid-sentence on a weak word.
2. **Finish the cut first:** cuts, cutaways and cards in place.
3. **`beats: "sync"`:** cuts, cutaways, cards, effects and the hook title move onto the nearest beat, each a third of a beat at most (0.15 s), in one change one undo takes back. A cut only moves through the pause before it, so no word is cut and captions stay on their words. The reply says what moved and by how much, and what stayed and why. A recut after it can knock cuts off the beat: sync again.
4. `beats: "show"` first to see the tempo, the bars in reel seconds, where the drop hits and what a sync would move.

A song is mastered loud, so its level under a voice reads low (20–35%): that's right. Under speech it dips and lifts like any music; with no one talking it leads.
