# Worked edits

Three typical requests and the calls a good edit takes. Word numbers come from `get_transcript`.

## 1. Talking head: "make this a 30 second reel" (and the footage holds less)

The transcript, abridged:

```
[0–6]   Hey guys, welcome back to my channel.
[7–15]  Um, so today I want to talk about pricing.
[16–33] Ah, actually, first let me tell you about my cat… anyway.
[34–43] So I tested 3 prices for my course, $9, $19, $49.
[44–53] The $9 price made me less money than the 49.
[54–60] Wait, no, let me say that again.
[61–72] The $9 price made 3 times less money than the $49 price.
[73–89] Because people value what they pay for, so if you sell a course, do not underprice it.
[90–95] Follow for more tips like this.
```

The edit makes four decisions:

- **Hook:** 61–72, the result, said cleanly in the retake.
- **Cut:** the warm-up, the cat story, and the first try at the result plus its correction (44–60).
- **Then:** setup, payoff, call to action.
- **Fixes:** misheard words.
- **Length:** what's left is about 17 s. Reaching 30 would mean putting the cat story or the botched take back, which loses viewers, so hand over 17 s and say why.

```json
update_plan {
  "expected_version": 1,
  "summary": "Opened on the 3x result, cut the intro and the cat story",
  "platform": "instagram",
  "hook": {"text": "My $9 course made *3x less*"},
  "segments": [
    {"from_word": 61, "to_word": 72, "note": "hook"},
    {"from_word": 34, "to_word": 43, "note": "setup"},
    {"from_word": 73, "to_word": 89, "note": "payoff"},
    {"from_word": 90, "to_word": 95, "note": "cta"}
  ],
  "captions": {"word_edits": {"88": "underprice"}}
}
```

What to tell the creator: "It's 17 seconds, not 30: that's all the strong material, and stretching it would mean putting the cat story back. It opens on your result ('3 times less money'), then the test and why. If you want it nearer 30, film 10 to 15 more seconds, like what happened after you moved to $49, and I'll slot it in. Have a look in ReelCut."

## 2. Several phone clips of a day out

Each `— clip b —` line in the transcript starts a new clip, and the clips are in filming order. Creators often re-shoot a line in a later clip, so compare clips and keep the best take. One reel can take ranges from several clips:

```json
"segments": [
  {"from_word": 212, "to_word": 230, "note": "hook (clip d)"},
  {"from_word": 14, "to_word": 41, "note": "arrival (clip a)"},
  {"from_word": 120, "to_word": 150, "note": "the food (clip c)"},
  {"from_word": 231, "to_word": 245, "note": "ending (clip d)"}
]
```

If a clip has no speech (scenery), add a short beat of it by time: `{"clip": "b", "start": 3.0, "end": 5.5}`.

## 3. Hinglish creator

Import with `language: "hi-IN"`. On the Mac the transcript comes in English letters ("aaj mai aapko bataungi…"), which is how Hinglish creators caption; the cloud writes Hindi words in Hindi script. Keep what comes unless the creator asks for another spelling (`word_edits`). Hindi transcripts have little punctuation, so sentences split at pauses; read for meaning, not full stops. Write hook text in the creator's own language mix: "₹99 wala plan *sabse kam* bika".

## 4. Tutorial: "keep it under a minute but don't lose any steps"

Tutorials can run to 60 s. The steps are the payload, so cut the explanations between them rather than the steps. Keep each step whole. Put the end result first ("here's the result, here's how") so the hook shows the payoff. Set `max_pause: 0.3` for a faster rhythm.
