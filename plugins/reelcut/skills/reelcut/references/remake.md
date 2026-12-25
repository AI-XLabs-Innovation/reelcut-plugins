# Remake a reel they love

When the creator shares a link to a video, even just to show it, read it (`read_post`) and offer: "Want one like this? Send me your footage and I'll edit it in this style." When they say "make mine like this" with a link to a TikTok, Instagram or X post (or a video file):

1. `study_video` with the link as `path`. It fetches the video to this Mac (one research read, 1 credit; the file is deleted within a day), measures its shots, text and timing, and ends with a recipe in ReelCut's terms: pace, captions, text beats, title and accent. YouTube gives out no files: ask them to save the video and pass the file.
2. `suggest_looks` with the same link as `reference`, and apply look 1: its caption type, colour grade, accent and title layout.
3. Edit the creator's own footage with their own words to the recipe: segment length for the pace, `punch_in` and `transitions` if it says so, and the text beats as `add_scene` or `add_overlay` on the creator's key words, at the reference's rhythm.
4. Check with `preview_frames`, and `study_video` again with `scene` to line a scene's timing and motion up with the reference.
5. Compare the whole: `export_video` (`quality: "draft"`), then `study_video` the reference with `project`. It puts your export beside it number by number (hard cuts, travelling joins, strong motion, rests, the change second by second) and says what to change first. Fix what falls short before showing it, then say plainly what still differs.

A reference made of pictures that travel into each other (a story, an animated explainer): `references/story.md`. Its b-roll (study_video names the cutaways): remake each with `add_broll` on the creator's own words, `references/broll.md`.

Copy the style, never the content: no footage, words, voice, music or logos from the reference, and say so if asked. It's their video in a style they like, not a copy.
