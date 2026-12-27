---
name: kinoclaw-create-reels
description: "Turn an interview, podcast, webinar or raw footage into vertical reels: find the moments in the transcript, cut on sentences, reframe by where the speaker stands, caption from the real words, add a hook and quiet music. Uses the KinoClaw tools."
---

# Reels From Long Footage

A good reel is one thought that needs no context. Find it in the text first, then look at the picture.

## 1. Bring the source in
Up to 100 MB per file; a long recording usually needs a smaller export or the relevant part (see `get_workflow(name="kinoclaw", topic="files-and-library")`). Ask: how many reels, for which platform, what the user wants to be known for, words that must not appear.

## 2. Read before watching
`transcribe(video_url, word_timestamps=true)`: up to 90 minutes, with speakers. Mark candidates:

| Look for | Because |
| --- | --- |
| A claim that surprises | It is a hook already |
| A number, a price, a mistake | Concrete things are remembered |
| A short story with an ending | It holds to the end |
| A question and a direct answer | It needs no introduction |
| Laughter, a pause, a raised voice | The energy is real |

Leave out anything that starts with "as I said" or needs a slide the viewer cannot see. Give the user a table: title, from-to, first line, why. They choose; nothing is rendered yet.

## 3. Shape each reel (15-60 s)
1. First two seconds: the strongest sentence, even if it was said later. Segments play in the order you list them.
2. Cut to the thought: remove repeats, side stories and long pauses. Do not change the meaning by cutting: a "not" that is cut out is a lie.
3. Boundaries from the word times: start 0.1 s before the first word, end 0.2-0.3 s after the last, never inside a word.
4. End on the payoff, not on "so yes".

## 4. Look at the frame
`extract_frames(video_url, mode="timeline", max_frames=30)`, `load_image`. For each segment write where the speaker stands: `focus_x` 0 is left, 0.5 the middle, 1 right. Wide shots with two people, slides and screens: `framing="pad"`.

## 5. One render
`cut_and_reframe_video(video_url, segments=[{start, end, framing: "crop", focus_x: 0.35}, ...], width=1080, height=1920, captions={})`
- 1-40 ranges, no overlaps, up to 300 seconds in total, each at least 0.3 s.
- The crop is fixed inside a range: when the speaker moves, split the range and give each part its own `focus_x`.
- `captions={}` takes the words from the speech. Names it misheard: pass corrected `captions.words` with the source times.
- The answer has a contact sheet and a report with source and output times. Look at the sheet before going on.

Several reels: one call each, start them together.

## 6. Finish
Order: music (`add_audio_to_video(audio_mode="mix", added_volume=0.12)`), logo (`overlay_images`), and captions last if they were left out before. Check: `watch_video(transitions=true, question="Is a word cut at any join? Is the head inside the frame all the time? Are the captions right?")`. All reels on one `show_board`, labelled by title.
More: `get_workflow(name="create-reels", topic="moments-and-framing")` has a worked example, framing cases, hooks, captions and defects.
