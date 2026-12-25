# Worked clipping example

"here's my podcast ep with Riya about leaving her job to freelance, can you make reels from it"

## The shortlist

| # | Words | Moment | Strongest line |
|---|---|---|---|
| 1 | 1852–1932 | first freelance invoice story | "I charged ₹5,000 for something I now charge ₹80,000 for" |
| 2 | 640–702 | why she quit | "My manager said I'd never make it alone. That was the push." |
| 3 | 3105–3190 | 3-step client pitch | "Step one, never send a portfolio first" |
| 4 | 2410–2470 | burnout admission | "Month four I cried in a Starbucks" |
| 5 | 2200–2330 | taxes, unresolved | skip: no payoff |

## The call

Clip 1's killer line is mid-story (words 1898–1910): it goes first, then the story up to it, then the lesson. No word plays twice, and every range is whole sentences.

```json
create_reels {
  "platform": "instagram",
  "reels": [
    {"title": "₹5k to ₹80k", "hook": {"text": "I charged ₹5,000. Now it's *₹80,000*"},
     "segments": [{"from_word": 1898, "to_word": 1910}, {"from_word": 1852, "to_word": 1897}, {"from_word": 1911, "to_word": 1932}]},
    {"title": "The client pitch", "hook": {"text": "Never send your *portfolio* first"},
     "segments": [{"from_word": 3105, "to_word": 3190}]},
    {"title": "Why I quit", "hook": {"text": "My manager said I'd *never* make it"},
     "segments": [{"from_word": 640, "to_word": 702}]},
    {"title": "Month four", "hook": {"text": "*Month four*, I cried"},
     "segments": [{"from_word": 2410, "to_word": 2470}]}
  ]
}
```

## What it reads back

```
reel 1 · “₹5k to ₹80k” · 26.1s · 3 segments · … · reads well: “I charged ₹5,000 for something I now…” to “Price the result, not the hour.”
reel 3 · “Why I quit” · 22.4s · 2 segments · …
  opens “Yeah, so to give you an example, my manager said I'd…” · ends “That was the push.”
  ✗ opens on “Yeah, so to give you an example,” before the point: start at 647 “my manager said I'd never make it…”
  → update_plan {"reel":"3","segments":[{"from_word":647,"to_word":702}]} mends it: 20.2 s, …
```

Send that `update_plan`; it reads the clip back again. Style them once all four read well.

## What to tell the creator

> 4 reels, listed under the episode in ReelCut's clip section:
> 1. **₹5k to ₹80k**: her first invoice (26 s)
> 2. **The client pitch**: her 3 steps (28 s)
> 3. **Why I quit**: what her manager said (20 s)
> 4. **Month four**: the burnout story (20 s)
>
> I skipped the taxes part: it never got to a point. Want me to export all four?
