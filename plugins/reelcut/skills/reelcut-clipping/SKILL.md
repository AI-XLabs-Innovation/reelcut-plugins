---
name: reelcut-clipping
description: Cut several short reels, TikToks or Shorts from one long video (a podcast episode, livestream, gameplay or gaming session, interview, webinar, YouTube video or long talking-head recording) with ReelCut's create_reels, then export them all. Use this whenever someone asks to clip a long video, find the best moments, clip a stream or gameplay, turn a podcast or YouTube video into shorts, repurpose a recording, make "a few reels" or "5 clips" from one file, or anything that means more than one reel from the same footage, even if they never say "clip". A single reel from short footage is the reelcut skill.
---

# Clipping long videos with ReelCut

A 40-minute podcast usually holds 5 to 10 moments that work alone. Find them, shape each into a reel that grabs in the first second and lands at the end, and hand the creator a batch to post. Every reel is its own edit of the same footage.

**Gameplay, a stream, sport, anything where the moment isn't in the words:** read `references/gameplay.md` first. Its moments are found by sound and stills, cut by time, and shown with the streamer's cam on top.

## What makes a clip work

Strangers watch it with no context, scrolling fast. It:

- **opens on its strongest whole sentence**: a claim, a number, a confession, a question, heard from its first word. Never half a sentence ("which nobody had tried…") or a run-up ("yeah, so I think, looking at last week…").
- **ends on the landing**: the last whole sentence that finishes the thought, and nothing after it. Not "so yeah, you know…", not the other person's "wow".
- **makes sense alone**: no "like I said earlier", no "they" or "that" nobody has named.
- **has one idea with a payoff**: a story that resolves, a tip that's usable, an argument that lands.
- **runs 15–30 seconds**, about 45 to 90 words. Longer only for a story that needs every line, never past 60. A list read out, a second example and an aside are what goes.

Moments worth hunting for:

| Moment | Example |
|---|---|
| contrarian or surprising claims | "Cold outreach works better than ads, here's why" |
| specific numbers and results | "We went from 2k to 40k in 3 months" |
| stories with a turn | setup, problem, "and then…", resolution |
| concrete how-tos | 3 steps, a framework, a script |
| strong emotion | the laugh, the vulnerable admission, the rant |

Skip warm-ups, ad reads, logistics ("subscribe", "next week we'll…"), what only makes sense after an earlier part, and back-and-forth that never resolves.

## The process

1. **Import** with `section: "clips"` and the right language (`hi-IN` for Hindi or Hinglish). The clips are listed under the long video in ReelCut's clip section. Long files take a while to transcribe; `list_projects` shows progress. A YouTube link goes alone in `paths`: ReelCut downloads it on the Mac first (up to 3 hours; a live stream once it has ended). Clip only the creator's own videos, or ones they're allowed to clip.
2. **Read everything in compact mode.** Call `get_transcript` with `detail: "compact"`. Page through with `from_word` until you've read it all: the best moments are often in the second half, once people warm up.
3. **Shortlist as you read.** Each moment's word range, why it works, and its strongest line.
4. **Pick and rank.** Choose the 3–8 strongest, best first. No two making the same point. A short recording may only hold two or three: say so rather than stretch thin moments.
5. **Shape each clip:**
   - **Start on the strongest line.** It often sits mid-answer: start there, or move it to the front and leave it out of its old place, so it isn't heard twice.
   - **Cut the run-up.** The host's question goes too, unless the answer makes no sense without it.
   - **Join whole lines.** Each range starts and ends where a sentence does, and the next one follows from it.
   - **Write `hook` text** (8 words or fewer, one `*highlighted*` word) and a short `title` for the app. It claims only what the clip says, by whom and how surely: "fell" isn't "sold".
6. **Create them all in one `create_reels` call.** Shared settings (`platform`, `captions`, `tighten`) go at the top level. On a fresh import the first clip becomes reel 1; a reel 1 the creator already edited stays, and if it's a YouTube edit the new reels are Shorts unless you pass another `platform`.
7. **Mend what it reads back, before any styling.** Under a clip marked ✗ is what's wrong and the `update_plan` that mends it: send that, or a better cut of your own, until it says "reads well". A clip it calls long loses its weakest lines, or stays when the story needs them.
8. **Style them.** **One style for the batch:** the whole-clip skill they chose, else the first that get_transcript's style line names, on every clip after `create_reels` (`update_plan` `recipe`, each `reel`). Don't ask which first.
9. **Review.** `preview_frames` with a `reel` where framing looks off; last before you report, `list_reels`. A clip marked ⚠︎ isn't finished: give it a scene, or say once that the face carries it (`preview_frames` has both calls).
10. **Report** one line per reel: what it's about and its length.
11. **When they approve,** call `export_video` with `reel: "all"`, then write each reel's post caption (reelcut-posting).

## Show the idea

Captions, stickers and big words only say the words again. For each clip ask: **what would a viewer need to SEE to get this?** Make that one scene, on the lines that say it, 3–10 s: `add_scene` with id `"idea"`. The skill's reply says where, with the call.

| Said | Shown |
|---|---|
| "You lose an hour a day looking for files" | a day as 24 blocks, one dropping out |
| "Same beans, and one shop charges double" | two identical cups, one price tag flipping to twice the other |
| "People think stretching stops injuries. It doesn't" | the claim on a card, struck through as they say it |

Draw the thing, or what changes, never the sentence. Labels of 2–4 words; no figure they didn't say. A clip carried by a face (a joke, a confession) may need none: `add_scene {reel, id: "idea", remove: true}`, once.

## Look like a clip

Without a skill on: one face full screen (the default crop, not `layout: "whole"`), big captions (`{style: "bold-pop", words_per_line: 3}`), a 4 s headline naming the speaker, and a change every few seconds (`zoom` 1.12 on alternate segments).

## Two-person conversations

Transcripts don't label speakers: work it out from questions and answers, "you" and "I".
- Keep both voices when the exchange is the point; otherwise centre the clip on whoever delivers the payoff.
- While one talks, the camera sometimes shows the other listening. The read-back names those words: a full-screen scene of what's said covers them.

An example `create_reels` call and a worked podcast walkthrough are in `references/example.md`.
