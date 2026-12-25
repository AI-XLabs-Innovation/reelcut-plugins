---
name: reelcut-youtube
description: Edit a long recording into a regular 16:9 YouTube video with ReelCut (a vlog, talking-head video, tutorial, review or podcast episode). It cuts mistakes, retakes, dead air and tangents, keeps the story, and adds chapters, zoom-on-cut punch-ins, subtitles, a title and a description. Use this whenever someone wants to edit a YouTube video (not a Short), make a long video "tighter" or "less boring", remove the pauses and "ums" from a recording, add chapters or timestamps, or get a video ready to upload to YouTube, even if they never say "edit". Vertical reels and Shorts are the reelcut skill; many short clips from one long video is reelcut-clipping.
---

# Editing YouTube videos with ReelCut

A YouTube viewer chose this video and will give it minutes, not seconds, as long as it never wastes their time. So a long-form edit isn't a reel stretched out. Keep the story whole and in order, and remove the friction: false starts, retakes, dead air, rambling, the "is this recording?" moments. Cut everything the way you would for a reel and it turns breathless and loses the creator's personality. Cut too little and people leave at the first slow minute.

With `platform: "youtube"` ReelCut renders the whole 16:9 frame at 1920×1080. Burned-in captions start off, and every export comes with an .srt subtitle file, so YouTube shows its own captions: viewers can switch them on, and YouTube can search them.

## The loop

1. **Find the footage.** `list_projects`, or `import_video` with the files in filming order. A long file takes a minute or two to transcribe; `list_projects` shows progress.
2. **Read all of it.** Use `get_transcript` with `detail: "compact"`, paging with `from_word` until you've seen the end. The best moments and the worst rambling are often late.
3. **Find the spine.**
   - What does the video promise, and where does it pay off?
   - Which parts serve that promise?
   - What's the strongest 5–15 seconds to open on?
4. **Write the edit in one `update_plan`.** Include:
   - `platform: "youtube"`
   - `segments`: word ranges in story order
   - `chapters`
   - `punch_in` if it suits the footage
   - a working `title`
   - a plain `summary`
   - `expected_version`

   `tighten` removes fillers and pauses over 0.6 s inside each range, so give it whole stretches, not sentence by sentence.
5. **Check it.**
   - `get_plan` lists stretches of continuous footage rather than every tightened cut, with the chapter times.
   - Fix any ⚠︎ warnings: chapters too short, too few chapters.
   - `preview_frames` at a few points if the framing or a title card matters.
6. **Hand it over** with the length before and after, what you cut, and the chapters (see "Talking to the creator" below). Call `open_in_app`.
7. **When they ask:**
   - `export_video` gives the MP4 and the .srt, and its result has the title and the description with chapters. Only when they ask for 4K: `quality: "4k"`, about three times the file and the wait; from footage smaller than 4K it only sharpens the text and graphics.
   - Then offer a thumbnail (reelcut-thumbnails, `format: "youtube"`).
   - Then offer Shorts from the best moments: reelcut-clipping on the same project. Those reels default to Shorts.

## What to cut, what to keep

| Cut | Keep |
|---|---|
| false starts and retakes: keep the last clean take | the story in its order: reorder only to open strong |
| "um", "uh", dead air (tighten does this) | reasoning and demonstrations, the parts people came for |
| tangents that never pay off | tangents that do pay off: personality is why people subscribe |
| saying the same point twice | a beat after a punchline or a reveal (see Pacing) |
| "is this on?", "wait, let me start again", setup chatter | **sponsor reads**: they're usually contractual; give a long one its own chapter |
| a long greeting: trim to one line or move it after the hook | the call to action and outro: YouTube's end screen needs the last 5–20 s |

Clipping skips ads because a Short has no sponsor. This is the creator's own video, so never cut a sponsor read unless they ask.

## The first 30 seconds

Most viewers decide in the first half minute.

- **Open on the payoff or the promise:** the result, the surprising number, the moment it went wrong. It can be a 5–15 second teaser lifted from later, followed by the intro. Or start straight on the promise: "By the end of this you'll know exactly how I price a project."
- **Greeting:** one line at most, after the hook. "Hey guys, welcome back to my channel" at 0:00 is where viewers leave.
- **Hook text** (a title card in the first 3 seconds) is optional on YouTube. It helps a talking head with a strong claim; skip it on vlogs.

## Pacing

- **`max_pause`:** 0.6 s by default here. Use 0.45 for fast, energetic talking heads and 0.8 for calm storytelling or tutorials where people follow along.
- **`punch_in: true`:** zooms in 12% at cuts, toward the speaker's face, so jump cuts look deliberate. That's the classic YouTube talking-head look. Each framing holds at least 2.5 s, so it never flickers. For one big line, give that segment its own `zoom` (1.2–1.3).
  - Turn it on for one person talking to camera.
  - Leave it off for vlogs and B-roll, where the shot already changes.
  - Leave it off for screen recordings, where zooming would crop the screen.
- **Mixed footage:** a tutorial alternating face and screen can stay unzoomed.

## Chapters

Chapters show on YouTube's progress bar and in search. Make 3–8:

- **Anchor each at its first word:** `{"title": "Why I quit", "from_word": 412}`. ReelCut times them from the edit, moves the first to 0:00, and adds them to the description at export. If the cut changes, they follow. Never type timestamps.
- **YouTube's rules:** at least 3 chapters, each 10 s or longer. `update_plan` warns when a chapter breaks them.
- **Titles:** short, specific and searchable: "₹5k → ₹80k", "3 pricing rules", "The mistake that cost me". Avoid "Part 2".

## Title, description and subtitles

- **`title`:** under 70 characters (about 60 shows on phones), with the main keyword early. It pairs with the thumbnail text, so don't repeat it there.
- **`post_caption` is the description:**
  - The first two lines show above "more": what the viewer gets, in the creator's voice.
  - Then any links or context.
  - Leave out timestamps; the chapters are added for you.
- **Subtitles:** word fixes (`captions.word_edits`) flow into the .srt too, so fix misheard names once. Tell the creator to upload the .srt in YouTube Studio under Subtitles.
- **Burned-in captions:** turn them on only if the creator wants them, for example a podcast where viewers watch muted. Use `captions: {enabled: true, style: "subtitle", words_per_line: 6}`.

## Callouts

`add_overlay` works here too, the way TV uses on-screen graphics:

- a **lower third** naming a guest the first time they speak, or opening a chapter with its title
- a **stat** when a number is the point ("₹80k a month", "3× faster"); a single number counts up to itself
- an **image** of the product or screenshot being talked about, from a file the creator gives you

Use a handful across the whole video, a few seconds each. Tie each to its words (`word`, `until_word`) so it follows the edit. More than that pulls attention from the person talking.

Sound effects from ReelCut's collection (`add_sound` with `sound` and `word`) work the same way: a `whoosh` or `page-turn` into a new chapter, a `ding` on the key tip, a `boom` on the reveal. They're originals, so YouTube won't claim them. Keep them rare in long videos, where they wear thin fast.

## Framing

The whole frame shows. A clip filmed upright, or in 4:3, gets black bars at the sides. If most of the footage is vertical, a Short may suit it better; say so before editing. There's no reframing slider here: the 16:9 frame is the shot.

## Talking to the creator

Plain words, and always the lengths. For example:

> Done: 18:42 → 12:31. I cut the false starts and retakes, the long pauses and the coffee-machine tangent, and kept your sponsor read. It opens on the ₹80k reveal, then your intro. Five chapters: 0:00 Intro, 1:12 Why I quit, 4:05 The first invoice, 7:40 Three pricing rules, 10:58 Month four. Zoom-on-cuts is on, so the jump cuts look deliberate. It's open in ReelCut. When you're happy I'll export it with subtitles and write the description.

If they want it shorter, ask which parts felt slow rather than trimming everything evenly.

## Keep it cheap

Long transcripts are big:
- Read the compact transcript once.
- Make one `update_plan` per round of changes.
- Let `get_plan`'s stretches tell you what's in the edit; don't re-read the transcript.

A worked example of a 14-minute tutorial edit, with the full `update_plan` call, is in `references/example.md`.
