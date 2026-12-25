# Other languages

Captions draw in every script, each in a face that keeps the style's look: Hindi and the other Indian scripts, Arabic and Urdu, Hebrew, Thai, Chinese, Japanese and Korean. Arabic and Hebrew read right to left, and capitals apply only where a script has them.

To make the reel in another language, translate it yourself and pass it in one `update_plan`:

```json
{"captions": {"translations": {"es": {"lines": [[13, 24, "La única regla que me ahorró más dinero"], [25, 29, "es la regla de las 24 horas."]],
  "hook": "La regla de las *24 horas*", "title": "La regla de las 24 horas"}}}}
```

- **Lines** are `[from_word, to_word, "text"]`, and each shows while its words are said, so give each phrase or sentence its own line. `get_plan`'s `languages` line says which kept words have no line yet.
- **The voice stays as filmed** unless they want it in their own voice (below). Only the captions, the hook and the title change; words shown big are left out, and text overlays stay as written.
- `preview_frames` with `language` shows it; `export_video` with `language: "en,es"` makes a video for each (`name v3-es.mp4`), with an .srt each for YouTube and Shorts.

## In their own voice

Whenever they ask for another language version ("make a Hindi version"), offer it in their own voice too: ReelCut has their voice say your translated lines in that language, each timed to the sentence it translates. That version mutes their filmed voice (ReelCut's music and effects stay), its captions follow the new speech, and it exports as its own file. The reel as filmed is untouched.

1. **Translate first,** as above, a line per sentence, and keep each about as long as what was said: a line that takes longer to say than its sentence is sped up a little, and past that it runs on into the next.
2. **Price first:** pass `"voice": true` with the language (`{"captions": {"translations": {"hi": {"lines": […], "voice": true}}}}`). The reply is the price: speech in their voice, 2 credits per 100 characters ("a Hindi voice for this 30 s reel is about 14 credits"). Tell the creator in a sentence and wait for their yes, then call again with `"voice": true, "credits": <the price>`. Nothing is spent until then.
3. **It needs their voice:** without one, `my_voice` `make` (free; it asks them first). Their voice speaks 44 languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia and Urdu among them, and Spanish, Portuguese, French, Arabic, Japanese…); for any other, say so plainly and keep that version captions-only.
4. **Fix and repeat cheaply:** the reply (and `get_plan`'s `languages` line) names a line that runs past its sentence: say it in fewer words and pass `voice: true` again; only lines new or rewritten since are said and paid for. A line that wasn't said costs nothing and is said next time. `"voice": false` takes the version back to captions only.
5. **Check:** `preview_frames` with `language`; once asked, `export_video` with `language`.
6. **Always say it's AI.** It's their voice made by AI: tell them so, and remind them to turn on the platform's AI label when they post it (Instagram's "AI info"). The export says so too.
7. **Their AI clone's videos:** the lips follow the words as filmed. For lips that match, offer a new clone clip saying the translated lines (`my_voice` `clip` with `say` in that language), priced as clips are and quoted on its own.
