---
name: kinoclaw-ad-variations
description: "Make 2-6 versions of one ad for testing: new opening hooks on a proven body, other voices, offers, languages or formats, with one thing changed per version and names that survive in the ad account. Uses the KinoClaw tools."
---

# Ad Variations

A test answers a question only if the versions differ in one thing. Decide with the user what is tested: the hook, the voice, the offer, the language or the format. The first three seconds decide most, so start with the hook unless they say otherwise.

## 1. Take the master apart
1. `search_assets` or import the file. `transcribe(video_url, word_timestamps=true)` for the words, `extract_frames(mode="timeline")` with `load_image` for the picture.
2. Find the seam: the end of a sentence that is also a cut. Note the exact second.
3. Check what crosses the seam: music, a running caption, a person in the middle of a gesture. Music through the seam will jump at the join; choose a pause, or rebuild the sound at the end.
4. Cut the body once: `trim_video(video_url, start_time=<seam>)`. All versions use this file.

## 2. Write the hooks (free)
Four different reasons to stay, not four wordings of one:

| Angle | First line | First picture |
| --- | --- | --- |
| Problem | "Your coffee is cold by ten." | A face after the sip |
| Result first | "This was hot eight hours ago." | Steam from the cup |
| Doubt | "I thought all of these were the same." | Two products side by side |
| Demonstration | no words for a second | The strangest true thing the product does |

A hook of 3 seconds holds 5-6 words, one of 5 seconds 8-10. Only claims the user can prove. Show the table, let the user cross out the weak ones before anything is paid.

## 3. Estimate, then shoot together
`estimate_generation(items=[...])` with one line per hook. Then start all hooks back to back, `label="hook A, problem"`:
- filmed: `generate_video`, the opening picture made or taken from the master, the same ratio as the body;
- typographic: `render_html_video` (workflow `render-html`), the cheapest and the clearest on mute;
- from existing footage: `cut_and_reframe_video`, a strong moment from the middle of the master moved to the front.

A hook that has to run into the body ends on its first frame: `extract_frames(video_url=<body>, mode="single", position="first")` as `last_frame_url`.

## 4. Assemble
`merge_media(operation="merge_videos", video_urls=[<hook>, <body>], canvas_video_index=1)`: the body sets the frame size. Voice of the hook: `add_audio_to_video` on the hook before joining. Captions only on the part that has none: if the body already has burned-in captions, caption the hook alone in a similar style.

## 5. Check and hand over
`watch_video(transitions=true)` on every version: the join, the loudness before and after it, the captions. Then one `show_board` with all versions and the original, labelled by angle; the user ticks the ones to run. Name by a pattern, `update_asset(id, name="spring_hook-problem_v1_9x16", tags=["spring-ad"])`, and deliver the table: file, what differs, length, credits.

More: `get_workflow(name="ad-variations", topic="test-matrix")` has other axes of a test, languages, formats and cheap ways to more versions.
