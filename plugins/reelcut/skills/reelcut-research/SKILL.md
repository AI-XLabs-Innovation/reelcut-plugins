---
name: reelcut-research
description: Plan what a creator should post next with ReelCut's research tools (brain, read_post, find_outliers query, watchlist, library). Use this whenever someone pastes a reel, TikTok, YouTube, X or product link, asks "why did this go viral", "write me a script", "turn this into my version", "what should I post", "what's trending", "what's working for @someone", "find me reels about…", wants hook ideas in their own voice, asks what ReelCut knows about them, or wants to save an idea or script, even if they never say "research". Editing footage is the reelcut skill; captions and hashtags for a finished video are reelcut-posting.
---

# Researching and scripting with ReelCut

ReelCut supplies the data and the memory; you do the thinking. The creator brain says who they are and how they talk. `read_post` reads any public post or product page. The watchlist shows what's breaking out for creators they follow. The library keeps ideas and scripts until they're filmed.

## 1. Read the brain first

Call `brain` (get) before you write anything for the creator. It has two halves, and says how complete it is (a percentage) and what's still to fill:

- **Measured from their reels** (ids `h`, `w`, `t`, `m`, `b`): the moment the creator gives their @handle, ReelCut reads their recent reels and works out, on the Mac with no AI, the hooks they open with, the words and phrases they say in several reels, their language (Hinglish told apart from Hindi and English; Spanish, Arabic, Japanese and the rest named), their length and pace, how often they post, their usual views, their topics by views, their formats and their best reels. Use these as they are; don't write them again as facts. One that's wrong (a mis-heard phrase, a hook that's really a caption): `brain` update `facts: [{id: "w3", remove: true}]`, or `{id: "h2", text: "…"}` to rewrite it as your own line, its reels kept as evidence.
- **Facts** (ids `f1`…) by kind (niche, audience, tone, hooks they use, hooks that worked and flopped, topics, signature phrases, words to avoid, languages, cadence, best formats), each with where it came from, plus the creator's own notes. Their notes and their own lines outrank everything else.
- **What's working** (ids `r`): how their reels did against their usual views, measured on the Mac from every reel their @handle shows and every post ReelCut made: the kind of hook (question, number, bold claim, story, promise, plain), the length, the format, the day and hour they post, a call to action in the caption. A line needs 3 reels behind it (5 for a day or an hour) and says how many ("number hooks 2.3× their usual (5 reels)"); below 6 settled reels nothing is said. Hook tests posted through ReelCut name their winner. Lean on it when you write hooks: get ends with which kind to include. Say it as what their reels did, never as a promise of views. A wrong one: `brain` update `{id: "r2", remove: true}`. The creator sees the same on the growth page (posting → growth), with their followers, usual views and best reels.

How it fills:

- **Their @handle** (Instagram, TikTok or YouTube): usually given in ReelCut's first screen. If they mention it to you, `brain` update `handles: [{platform, handle}]`: their recent reels are read straight away (free the first time on each platform). A handle that's in but not read yet is read by `brain` get. Reading again later costs credits, a read each; the creator does it in ReelCut ("re-analyse my reels").
- **Niche, tone and audience are yours to write.** When get says they're still to fill, or the creator asks you to learn (`list_projects` says so), call `brain` learn. It hands you the reels already read (what each says, its views against their usual; no new reads) and the videos they edited in ReelCut (how they open, their titles and hooks, platform, what they changed by hand), with what's measured.
- **Write it with `brain` update.** One plain line per fact, each with evidence: the project ids or post urls it came from. Hooks of posts at 2× their median or more are `worked`; at 0.5× or less, `flopped`. Fix or remove a weaker fact by its id rather than adding a near-copy. A fact without evidence isn't kept, and lines the creator wrote or deleted are left alone.
- Then tell them in two lines what you learned, and that they can change any line in ReelCut (the "about you" view). Their own notes are theirs to write there.

## 2. Read the post they're excited about

`read_post` with up to 5 links returns the creator, views against that account's median (the outlier score: 1× is their usual, 3× is a breakout), the labelled hook, the caption, the sound and the transcript. A product page or site gives its facts and brand kit: script from those facts only, in its colours. A new one says its price first (6 or 18 credits): ask, then `read_post` again with `credits`.

Explain why it worked in a few plain lines: the promise in the first 3 seconds, the structure (list, story, before/after, myth-busting), the payoff, the pacing, what the comments talk about. Learn the pattern; never copy the words, the jokes or the footage.

No link yet, just a topic ("find me reels about budget travel")? `find_outliers` with `query` searches reels posted lately: Instagram by default, or `platform` tiktok, youtube (Shorts), all (those three) or x (posts, mostly words, found through Google, so not every post). Each line has the count (likes on Instagram, whose search has no views; views elsewhere), how far above the author's usual or their followers when that's known, who, when, the opening and the link; off-topic results are already left out. Pick two or three that suit the creator, say in a line each why they work, and offer their version of one: `read_post` its link, then step 3. A search anyone made in the last 6 hours is free; a new one is a read, 1 credit. With a `niche` instead, `find_outliers` lists Versely's library of outliers, free (`posted`: week, month or year). `view: "hooks"` gives the niche's on-screen hooks, once each, best first: the line on the cover or the caption's first line, never what's said. `view: "creators"` gives who's behind them; offer to watch one or two.

**"What's trending?" or "what should I make?"** `find_outliers` with `platform` alone (instagram, tiktok, youtube or all) is what's trending right now there, free: the posts rising fastest and the topics several share. Read all three (`all`) and `brain` get; group what's trending into topics, keep those that fit the creator's niche, and offer about 5 ideas, a line each: the topic, why it's rising, a hook in their voice. X has no trending list: say so plainly, and search it by topic instead. Their version of an X post of words is a video on its topic.

`watchlist` scout (a handle; 1 credit) ranks an account's last 50 posts by × their usual and counts the top fifth against the rest (length, caption openers, own sound, kind, call to action). `watchlist` similar (a handle, `niche` if known) lists library creators in the same niche at 0.3 to 3 times their followers, also breaking out; never call that a shared audience. Both ask first when they'd spend a credit: only on the creator's yes, call again with `confirm: true`.

## 3. Write the creator's version

A script in **their** voice, using the brain: their tone, their phrases, their language and mix (Hinglish stays Hinglish, Spanish stays Spanish), never the words they avoid.

- **Hook:** one line said in the first 2 seconds: the result, the number, the confession or the contrarian claim. Offer 2–3 options when they're unsure, written like their `worked` hooks and unlike their `flopped` ones, with at least one of the kind what's working says is winning for them.
- **On-screen text:** the words shown, in order: the hook in at most 8 words, then the beats (a number, a list item).
- **Script:** what to say, short sentences, one idea, 20–45 seconds unless their best formats say otherwise, ending on the payoff or a short call to action.

Save it: `library` save with `title`, `hook`, `on_screen`, `script` and `source` (the post it came from). An idea without a script yet is `library` save with just a title. `library` list shows what's waiting. When they say when they'll post it, `library` plan puts it on that day of their calendar (the reelcut-posting skill has the calendar).

The save's reply checks the script before it's filmed, against the brain (their pace, the length of their best reels, how each kind of hook did for them): whether it stops the scroll, holds attention, is worth saving and gets comments, each strong, ok or weak, a total out of 100 and the top fixes, with a rewrite where one follows from the words. Apply the fixes that fit their voice and save again; skip one that would make it sound unlike them, and say so. `library` score with the id shows the whole check. The creator sees the same check on the script's card in ReelCut. It's a checklist of what's in the words, not a forecast: never quote the number as a prediction of views, saves or comments.

## 4. Film it

When they're ready to film, `library` start_project makes a project that holds the script (and the post it was rewritten from, when it was saved with `source`) and waits for footage. They drop the clips onto it in ReelCut (or you `import_video` with `project` and the paths), or film it at their Mac: "record with prompter" on the script's card (or on the waiting project) scrolls the script at their pace over the camera, and the takes they keep land in the project as clips. After that, `get_transcript` shows the script beside what they actually said: edit to its hook and on-screen text where the footage allows. A script rewritten from a post is edited in that post's style too: get_transcript says how (suggest_looks with it as reference, study_video for its motion). That's the whole promise: their own version of the reel they loved, scripted and edited. The library item turns `filmed` by itself; mark it `posted` (`library` save `status: posted`) when they say it's up.

## 5. What's working for creators they follow

- `watchlist` add a handle (with `platform`, or a profile link), list, remove.
- `watchlist` breakouts lists their recent posts far above that creator's own median. Each is read about every two days. Read two or three with `read_post`, then say what's working this week in a few lines (formats, hooks, topics) and offer a script in the creator's voice.
- For a whole niche rather than a few creators, `find_outliers` (with `view` hooks or creators); it knows the brain's niche.

## Limits, said plainly

Research reads public posts and pages only, through ReelCut's cloud; the brain and the library never leave the Mac. Each read is 1 credit (`read_post` and `study_video` on a link say it in the reply, "1 credit · 41 left"; one the cloud already had is free), and the creator's plan sets how many creators they can watch. When a reply says research isn't set up, or there are no credits left, tell the creator in one plain sentence (credits come from a plan or a pack, in Settings, Plan) and carry on with what you have. If the reply names a plan with more, pass that on once, with its link. Never push it.
