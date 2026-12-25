---
name: reelcut-posting
description: Write everything that goes with a finished reel, TikTok, Short or YouTube video (the post caption, hashtags, YouTube title and description, call to action and trending-sound advice), post or schedule it to the creator's own accounts with post, plan their posting calendar (library calendar and plan), and research what's working in the creator's niche with ReelCut's find_outliers and trending_sounds. Use this whenever someone asks for a caption, hashtags, a title, "what should I write", "how do I post this", "post it", "schedule it for Friday", "plan my week", "what's on my calendar", "how did it do", "what's working for me", "what's trending", hook ideas, or what's getting views in their niche, even if they don't mention posting. Editing the video itself is the reelcut skill.
---

# Posting with ReelCut

A great reel can still flop on a lazy caption. The caption decides whether people read, save, share and search their way to it. Write it in the creator's voice and language. Then save it on the reel with `update_plan` → `post_caption`; the app shows it on the export screen with a copy button, so the creator pastes it while posting from their phone.

## Posting it for them: `post`

ReelCut can post the finished reel to the creator's own Instagram, TikTok, YouTube, Facebook, X, Threads or LinkedIn, now or at a time. It goes out from ReelCut's cloud even with the Mac closed, and the app tells the creator when it's up.

1. **Export first** (`export_video`), and save the caption (`update_plan` → `post_caption`) and, for YouTube, the title (`title`). `post` posts the reel's latest export with them.
2. **Call `post`** with `to` (platforms like `"instagram"` and `"tiktok"`, `@usernames`, or `"all"`) and `at` (`"now"`, or a time like `2026-10-20T19:00` in the Mac's time zone). The first call only shows what goes where and when.
3. **Show the creator that and ask.** It posts publicly in their name. On a clear yes, call it again with the same arguments and `confirm: true`. Never confirm on their behalf.
4. **No accounts yet?** The creator connects them once in ReelCut (Settings → Posting, or the export screen's "connect"). Instagram needs a Creator account; switching is free in Instagram's settings.

- **Trending sounds:** a reel with the real song already in it (`add_sound` `song`) posts as it is. No posting API can add a sound, so if the reel was left without music for one, send TikTok as a draft (`tiktok_draft: true`): it lands in their TikTok inbox to add the sound and post. For Instagram, they post from the phone instead (the export screen's AirDrop).
- **4K:** a `quality: "4k"` export is for YouTube and for keeping. Instagram and Threads don't take it through `post`, so export at the default quality for them; `post` picks that file when a version has both.
- **Clips from one long video:** schedule them a day or two apart, at the hour their audience is online (one `post` per reel), rather than all at once.
- **`post` with `action: list`** shows the accounts, what's scheduled and what went out, with links or what went wrong; `cancel` or `move` a scheduled post by its id.

## Their calendar: `library` with `action: calendar` and `plan`

ReelCut keeps one content calendar (in the app: posting → calendar). Ideas, scripts and projects sit on the day they're planned for; scheduled and posted entries are the real posts, so whatever you schedule with `post` shows up there, and moving it there moves the post.

- **Read it:** `library` `action: calendar` (with `date` for another month) gives the goal (the creator's, or how often they post now), each day's entries with their ids, what isn't planned yet (readiest first) and the open days the goal still wants filled.
- **Plan a day:** `library` `action: plan` with `id` (a library id like `i4`, or a project's id or name) and `date` (`2026-10-30`, or `none` to take it off). A plan isn't a post: nothing goes out until it's exported and scheduled with `post`.
- **"Plan my next two weeks":** read the calendar, then propose which item goes on which open day: exported and edited projects first, then filmed, then scripts, then ideas, one idea per day, at their goal. Show the list and plan only what they say yes to.
- **When a planned project is exported,** offer to schedule it for its planned day at the hour their audience is online.

## How it did: `post` with `action: stats`

ReelCut reads each platform's own numbers for every post it made (views, likes, comments, shares, saves), every couple of hours while a post is new and daily to 30 days. `post` `action: stats` (`days` 7, 30 or 90) gives the totals, each platform, and each post against the creator's usual (the median of their posts at least two days old).

- **Lead with the one thing that matters:** the best post and how far past their usual it went, then what made it work (the hook, the first 2 seconds, the format, the length), in a sentence.
- **Offer the next one:** for a post at 2× usual or more, offer another in that pattern on a new topic (the reelcut-research skill writes it). For one well under half, say what to try next time, without blame.
- **Early numbers aren't a verdict.** A post under two days old is still finding its audience; say so rather than judging it.
- **Compare like with like.** Views differ by platform (X counts impressions), so compare a post with the creator's own usual, not with other platforms.
- **What's working comes with it.** The reply ends with what's working for them across every reel their @handle shows and these posts (the kind of hook, the length, the format, the day and hour, a call to action), each line with how many reels say it, and any hook test's winner. Use it for "what's working for me?" and when you suggest the next post. The creator sees it on the growth page (posting → growth), with their followers, usual views, likes and comments per view, every recent reel's views and their best reels; refreshing it there reads their reels again (free within 6 hours of a read, otherwise a credit a read).
- **Hook tests:** to learn which opening wins, post each version through ReelCut (`post`) to the same platforms, a day or more apart. After two days ReelCut compares their views and records the winner (it shows in `brain` get and on the growth page); trial reels posted from the phone aren't measured.

## Captions by platform

**Instagram**
- **First line:** a hook, under about 125 characters, because that's what shows before "more". Don't repeat the on-screen hook; extend it.
- **Then 1–3 short lines** of value or context. Line breaks help reading.
- **A call to action that earns an action:** "save this for your next launch", "comment PRICE and I'll send the template", "send this to a friend who undercharges".
- **3–5 specific hashtags** at the end.

**TikTok**
- Shorter: 1–2 lines.
- TikTok is a search engine for young viewers, so use the words people search for ("how to price a course"), not just clever lines.
- 3–5 hashtags.

**YouTube Shorts**
- A **title** of 60 characters or fewer with the main keyword early. It's the most important text for Shorts.
- A 1–2 line description.
- `#shorts` is optional; add 2–3 topic hashtags.

**YouTube videos (regular 16:9 uploads)**
- **Title:** save it with `update_plan` → `title`. Keep it under 70 characters (about 60 shows on phones), with the main keyword early. It carries the curiosity; the thumbnail text adds to it rather than repeating it.
- **Description:** `post_caption` is the description.
  - The first two lines show above "more": the hook, then what the viewer gets.
  - Then any links or context.
- **Chapters:** never type timestamps. ReelCut adds the chapters, timed from the edit, when it exports.
- **Hashtags:** up to 3 at the end. YouTube shows them above the title.

When the creator posts the same reel to several platforms, write one version for each and say which is which. Store the one for the reel's `platform` in `post_caption`.

## Hashtags

- Use specific tags over giant ones: `#coursecreator` beats `#business`, and `#jibhi` beats `#travel`. Big tags bury new creators.
- Mix one niche tag, one topic tag and one community or location tag.
- Use 3–5 in all. More looks like spam and doesn't help reach.
- Skip `#fyp`, `#viral` and `#explore`; they do nothing.

## Language and voice

- Match how the creator talks: casual, lowercase, emoji or none, Hinglish in English letters ("₹99 wala plan sabse kam bika 😅") when that's their style.
- Read their transcript for their phrases. A caption in their own words feels native; one that sounds like a marketer feels like an ad.

## Music and trending sounds

`trending_sounds` (with the creator's `niche`) shows what's trending on TikTok and Instagram now, each with the id `add_sound` `song` takes. The real song can go in the reel itself, cut to its beat (1 credit, price first; the reelcut skill's `references/songs.md` has the craft). TikTok marks songs cleared or not cleared for business accounts; a real song can get a post muted, mostly on business accounts, so a brand account picks a cleared one or an original. A reel that has the song in it posts as it is: don't add another sound on top. When the creator would rather add the sound in the app (a sound only the app has, or no music in the export), tell them:
1. Post the exported video from their phone, exported with no music under it.
2. In the app, pick the trending sound in the creator's niche: the one the hook was timed to, if there is one.
3. Set it to about 5–15% volume, so the voice stays clear. ReelCut has already cleaned and levelled the voice.

On Instagram, a small ↗ arrow next to a sound means it's trending.

## Researching what's working: `find_outliers`

`find_outliers` lists TikTok and Instagram videos in a niche that got far more plays than their account size predicts: 50×, 500× and more. The data comes from Versely's library. Call it without arguments to list niches. `view: "hooks"` lists just the niche's on-screen hooks (cover line or caption's first line, never what's said), once each, best first; `posted` keeps the last week, month or year. Use it:

- before writing a hook or hook text, to see which patterns are pulling now ("pov:", "I tried X for 30 days", a number-led claim)
- when a creator asks "what should I post?" or "why isn't this working?"
- what's trending right now on a platform, not in a niche: `find_outliers` with `platform` alone (instagram, tiktok, youtube or all), free. Turn it into ideas as the reelcut-research skill says. X has no trending list, only search.
- to pick a format (talking head, list, story) and a length

How to read it:
- **Score** is plays divided by followers. High scores from small accounts are the most useful signal, because the content carried them, not their following.
- **Look at the hook:** the structure, the first three words, the specificity. Then turn the pattern into one that fits this creator's footage and words.
- **Never copy** a hook, caption or idea word for word. Learn the shape; use the creator's substance.
- **Coverage:** the data is TikTok and Instagram only; nothing from YouTube yet.

When you report back, keep it scannable: 3–4 patterns, one line each, with one real example (account size → plays) and one hook adapted to this creator. The caption itself goes first, in a block they can copy.

Write captions in the creator's voice: `brain` (get) says how they talk and what to avoid. A pasted post, a script, the watchlist or the library is the reelcut-research skill.

## Posting rhythm

- **Consistency beats perfect timing.** A steady 3–5 posts a week grows accounts more than one perfect post.
- **Timing:** suggest posting when their audience is online (Instagram Insights → Most active times) rather than quoting universal "best times".
- **Clipping a long video?** Spread the reels across days instead of posting them together.

## Examples

**Instagram, English**
```
I tested 3 prices for my course. The cheapest one lost 💸

$9 sold the most copies and made 3x less money than $49.
People value what they pay for.

Save this before you price your next launch.
#coursecreator #pricingstrategy #digitalproducts #solopreneur
```

**TikTok, Hinglish**
```
₹99 wala plan sabse kam bika 😅 pricing ka asli funda
#coursecreator #pricingtips #creatorindia
```

**YouTube Shorts title**
```
Why my $9 course made 3x LESS than $49
```
