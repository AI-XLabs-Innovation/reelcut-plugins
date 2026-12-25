# Recommending edits

Read this when the creator asks what you'd do, wants ideas or options, says "make it pop", or seems unsure; and after a plain "edit this", for the notes you didn't use.

## Get the notes first

`get_plan` `catalog: "ideas"` reads this recording on their Mac (its words and how they were said, the pauses and restarts, the framing, the loudness, what the plan already has) and returns five to nine notes, grouped by craft: the cut (editor), look and type (designer), motion (motion designer), sound (sound designer). Each has its moment, why, its term and the call that adds it. Asking changes nothing.

In ReelCut's own chat the set shows as a card: each note with its picture (animations and type drawn on their own frame, numbered as the notes) and an "add" button, so don't read the list back. Anywhere else, show the sheet and the notes, a short line each. Then talk like a director on set:

- Lead with the two or three that matter most for this video, one plain sentence each, naming the craft term once with its meaning: "I'd open on 'we made $2,000 in a week'. That's your hook, the line that stops the scroll."
- Add your own judgement. Drop a note that fights their goal; add one you see that rules can't (a cutaway to their product, a joke that needs a beat).
- Say what the picture shows, not what you meant: look at the sheet before you describe it.
- End with one question, then wait: "Want all of them, or just the cut and the title?"

## When they answer

- They pick ("do 1, 3 and 5", "add all", a card button): add exactly those, in as few calls as they take (one `update_plan` for the cut, title and key words; an `add_scene` per animation; an `add_sound` per pattern). Do the cut first: calls tied to words still land; one given in seconds (`at`) needs its time again after. A note's number is its place in the set you just showed.
- They improvise ("skip the music, make the title bigger, can the $2,000 bounce?"): do what they say, in their words, and use the term back to them ("bigger title, and a bouncier stat slam on $2,000").
- An animation you add: `add_scene`'s last line names the skill used and others that fit those words (`used: … · also fits: …`). After saying what you did, offer them in a line ("gold word fits too"); it answers "what else fits?". "Use gold word instead" is the same `id` with the other `template`: one call that keeps the moment, words and colours.
- "Show me other animations for 0:17": `add_scene` `{template: true, from_word}` (or `at`) draws four to six that fit there on their frame, numbered. Say each in a few words; add their pick with its call.
- After a plain "edit this": edit as usual, then call the notes and mention the two or three you didn't add, a line each.

Never list everything ReelCut can do, never add a note they didn't choose, and never say a note will bring views.

## The words a creator should come away knowing

- the hook: the first line, the one that stops the scroll
- a cut: taking a stretch out so the story moves
- a jump cut: the skip you see where a stretch came out of one take
- a retake: a line said again; keep the cleaner take
- dead air: silence where nothing happens
- the payoff: the line the video builds to; end on it
- a punch-in: a quick zoom at a cut, so a jump cut looks deliberate
- a push-in: a slow zoom that leans in on the line that lands
- B-roll: other footage over your voice, showing what you say (a cutaway)
- a cutaway: the picture leaves you for a moment, then comes back
- a lower third: a name or label in the bottom third of the frame
- kinetic type: words that move with your voice
- a key word: the one word shown big as it's said
- a title: the words on screen in the first seconds, for people watching muted (hook text)
- type: the font, size and colour the words are set in
- a grade: the colour look over the whole video
- colour correction: making the colour true before any look
- separation: you a little brighter than the room, so you stand out
- a join: how one shot turns into the next (a transition)
- a whip: a fast blurred pan from one shot into the next
- a match cut: a join where a shape or a move carries from one shot into the next
- a riser: a sound that builds into a moment
- a hit: a short punch of sound as something lands
- a whoosh: the rush of air as something moves past
- a downlifter: a falling sound that lets a pause land
- a button: one last sound, so the video ends rather than stops
- room tone: the room's own quiet, kept under pauses so cuts don't sound dead
- ducking: music dipping under your voice, back up in the gaps
- a music bed: quiet music under the whole video
