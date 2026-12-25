# ReelCut for Claude

ReelCut's editing skills for Claude. With them, Claude edits your raw clips into Reels, TikToks, Shorts and YouTube videos in the [ReelCut](https://usereelcut.com) Mac app: it finds your hook, cuts the pauses, styles the captions and frames it for vertical. ReelCut edits on your Mac and never uploads your video to edit it.

**You need the ReelCut app too.** ReelCut for Mac is a paid app, sold on [usereelcut.com](https://usereelcut.com/pricing): these skills only tell Claude how to edit, and the app has the tools that do it. To add them, open ReelCut, click **connect your ai**, then **add to claude**. Every step is on [usereelcut.com/add-to-claude](https://usereelcut.com/add-to-claude).

## Add the skills

**Claude app (Mac) or claude.ai**

1. Open **Customize → Plugins**, then **Add → Add marketplace**.
2. Paste `AI-XLabs-Innovation/reelcut-plugins` and add it.
3. Install **ReelCut**.
4. Turn on **Sync automatically** for the marketplace, so new versions of the skills reach you on their own.

**Claude Code**

The ReelCut app installs these skills for Claude Code and keeps them up to date, so you don't need this plugin there. To use the plugin instead:

```sh
claude plugin marketplace add AI-XLabs-Innovation/reelcut-plugins
claude plugin install reelcut@reelcut-plugins --scope user
```

Then turn on updates: `/plugin` → **Marketplaces** → **reelcut-plugins** → **Enable auto-update**.

## What's inside

| Skill | For |
|---|---|
| `reelcut` | Editing a reel, TikTok or Short: the hook, cuts, captions, titles, sound |
| `reelcut-clipping` | Many short clips from one long video |
| `reelcut-youtube` | Regular 16:9 YouTube videos |
| `reelcut-thumbnails` | Covers and thumbnails |
| `reelcut-motion` | Motion design: kinetic type, mockups, charts |
| `reelcut-research` | What's working in your niche, and scripts in your voice |
| `reelcut-posting` | The post's caption, and posting or scheduling it |

This repository is built from the ReelCut app's own skills, so it changes with ReelCut's releases.

## Licence

The skills are proprietary and belong to AI XLabs. You may install and use them with ReelCut for Mac; see [LICENSE](LICENSE). Claude is a trademark of Anthropic, and ReelCut isn't affiliated with Anthropic.
