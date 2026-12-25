---
name: reelcut-thumbnails
description: Design YouTube thumbnails, Reel, TikTok and Shorts covers, and Instagram grid covers from the creator's own footage with ReelCut's make_thumbnail. It handles collage, face, split, minimal and creator layouts, the creator lifted out as a white-outlined sticker, big titles and handwritten labels. Use this whenever someone asks for a thumbnail, cover, cover image or title card, wants their video to "look clickable", or shares a thumbnail they like and wants one like it, even if they only say "make it look like this".
---

# Thumbnails and covers with ReelCut

A thumbnail is an ad for the video, judged in a fraction of a second at the size of a postage stamp. It wins on one thing: an instant reason to click. `make_thumbnail` builds one from the creator's real frames. You choose the frames, the layout, 2–4 words and a colour. It lifts the creator out of a frame as a sticker with on-device subject lifting, lays everything out, saves a full-size JPEG to `~/Movies/ReelCut`, and shows you a preview. Look at the preview and refine; good thumbnails take two or three passes.

## What makes people click

- **One focal point.** A big face or one striking subject. If everything is shouting, nothing is.
- **A face with emotion**, cut out large: surprise, delight, disbelief. Eyes visible. On phones, faces outperform scenery.
- **2–4 words that add to the title.** The thumbnail text and the video title work as a pair; repeating the title wastes the space. Create a gap: "I quit", "₹5k → ₹80k", "don't do this".
- **Contrast.** Bright accent text on darkened or busy footage. The layouts already darken behind text.
- **Readable at about 120 px wide.** That's how it appears in a feed. Fewer, bigger words.
- **A consistent style** across a creator's videos, so their audience recognises them in the feed.

## Choosing a layout

| Content | Layout | Why |
|---|---|---|
| travel, lifestyle, day-in-my-life vlogs | `collage` | many moments sell the experience; one huge place name anchors it |
| talking head, advice, story, reaction | `face` | the creator's expression is the hook |
| a creator's tips, challenges or series | `creator` | a vivid frame, the creator cut out with a white edge, a huge chunky lowercase title tucked behind the head, 1–2 blue pill `labels` |
| transformation, before/after, this vs that, tutorials with a result | `split` | the gap between two pictures is the curiosity |
| aesthetic, fashion, calm, cinematic | `minimal` | the image is the point; a quiet title |

## Choosing frames

Find candidate moments in the transcript (where they react, arrive somewhere, reveal something). Then call `get_frames` with those word numbers to actually look before choosing. For vlogs with little speech, start with `get_frames` and `storyboard: true`: the whole video in one image, each frame labelled with its time. Pass photos by `word`, `reel_time` or `clip` with `time`.

- **Cut-outs** (`cutout: true`) work best with a clear person or object against a simpler background, with the face visible, not mid-blink and not motion-blurred. Half-body shots read best. The face layout cuts out the hero automatically if you don't pick one.
- **Label what the picture shows,** not what's being said at that moment. Narration often runs ahead of or behind the shot, so a "my dreamy cottage" line can land on a shot of gravel. Look first, then label.
- **Collage:** pick the most iconic wide shot as the hero (the first non-cutout photo). Add 2–5 tiles of distinct moments (place, food, activity, view), each with a 2–3 word handwritten `label` with a `*highlighted*` word ("my dreamy *cottage*"), and 1–2 cut-outs of the creator.
- **Split:** two frames that show the contrast, with short labels ("before" / "after", "₹500" / "₹5,000").
- **Creator not in the footage?** Scenery and B-roll vlogs often never show the person. Say so first, make the best version with what's there (the parrot, the dish, the view as the sticker), and offer to add a short clip of them: `import_video` with `project` adds it to the same project, and then you can cut them out.

## Formats

| `format` | Size | Where it shows | Layout notes |
|---|---|---|---|
| `youtube` | 1280×720 | YouTube | YouTube covers the bottom-right corner with the duration, so keep it clear. |
| `cover` | 1080×1920 | Reels, TikTok, Shorts | Keep text in the top half; the apps cover the bottom with their buttons and caption. |
| `grid` | 1080×1440 | Instagram profile grid | It crops the cover, so keep the subject and title central. |

Make a `cover` and a `grid` version when the creator posts Reels, and a `youtube` one for long videos.

## Titles and colour

- The `kicker` is a small line above the title ("48 hours in", "I tried", "day 30"). The `title` is the big part; put `*stars*` around the word that should pop.
- **Face layout:** 2–4 punchy words, set in caps automatically ("I saw a *ZEBRA*").
- **Collage:** usually a place or number as the giant word, with the kicker for context.
- **Creator layout:** 2–5 words, set in lowercase, the `*starred*` word in yellow ("the *24 hour* rule"). `labels` takes one or two short pills ("day 30", "free tool"); without them the kicker becomes the pill.
- **Accent colour:** pick one that contrasts with the footage. Lime `#C8F560` and yellow `#FFE135` pop on greens, blues and skin tones; pink `#FF375F` works on outdoor scenes; cyan `#00E5FF` on warm, orange footage. Keep the same colour across a creator's series.

## Refining

After each `make_thumbnail`, look at the preview and ask:
1. Can I read the words at thumbnail size? If not, make them fewer and bigger.
2. Is the face or subject big and clear? If not, choose a closer frame or a cut-out.
3. Does one thing stand out? If not, remove a tile.
4. Is anything important under the bottom-right corner (YouTube's timestamp) or the bottom of a cover? Move it.

Then call again with only what changes. The spec is saved on the reel, so you don't need to resend everything.

Tell the creator where the file is and offer one variation ("want a version with your reaction face instead?").

Worked examples for each layout, including the "48 hours in Jibhi" travel collage, are in `references/examples.md`.
