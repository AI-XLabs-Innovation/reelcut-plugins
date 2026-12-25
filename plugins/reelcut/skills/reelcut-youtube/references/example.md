# Worked example: a 14-minute tutorial

A creator recorded "How I edit my reels on my phone": 14:20 of talking to camera with screen recordings in between, in clips `a` (camera) and `b` (screen). Their message: "can you clean this up for youtube? it's way too long and I mess up a lot".

## What the compact transcript showed

```
[0]    Hey guys, welcome back to my channel, today…
[31]   so the app I use is… wait, let me start that again.
[44]   The app I use for every reel is CapCut, and here's why.
[180]  — clip b — (screen) So first, import your clip…
[640]  okay my coffee machine is going crazy, one second
[655]  Right. Step four is captions…
[1210] This one setting made my reels look ten times better.
[1388] That's it! If this helped, subscribe, and I'll see you next week.
```

- The strongest line is the "ten times better" setting at word 1210.
- There are retakes at 31–43, the coffee machine at 640–654, and long pauses during the screen recording.

## The edit

- Open on a short teaser of the payoff, then the intro.
- Keep the steps in order.
- The camera parts get zoom-on-cuts. Screen recordings shouldn't, but `punch_in` applies to the whole video, and here the zoom alternates on the screen parts too. So leave it off for this tutorial.

```json
update_plan {
  "expected_version": 1,
  "summary": "YouTube cut: teaser first, retakes and the coffee break out, chapters",
  "platform": "youtube",
  "title": "How I edit reels on my phone (one setting changes everything)",
  "max_pause": 0.8,
  "segments": [
    {"from_word": 1210, "to_word": 1232, "note": "teaser"},
    {"from_word": 0, "to_word": 12, "note": "intro"},
    {"from_word": 44, "to_word": 639},
    {"from_word": 655, "to_word": 1400}
  ],
  "chapters": [
    {"title": "The one setting", "from_word": 1210},
    {"title": "Why CapCut", "from_word": 44},
    {"title": "Importing and cutting", "from_word": 180},
    {"title": "Captions", "from_word": 655},
    {"title": "Export settings", "from_word": 1210}
  ],
  "post_caption": "The exact steps I use to edit every reel on my phone, including the one export setting that made mine look ten times better.\n\nApps: CapCut (free)."
}
```

- **Teaser and chapters:** "The one setting" and "Export settings" both start at word 1210. Chapters are timed in the order you list them, so the first takes the teaser at 0:00 and the last takes the same words where they play again, at the end.
- **Reordering:** use it only for a teaser. Long-form viewers follow a story in order.

## What to tell the creator

> Done: 14:20 → 9:48. It opens with a 10-second peek at the export setting, then your intro and the steps in order. I cut the restarts, the coffee machine and the long silences while the screen recording loads, but kept short pauses so people can follow along. Five chapters. It's open in ReelCut. When you're happy I'll export it with a subtitles file for YouTube and write the description.
