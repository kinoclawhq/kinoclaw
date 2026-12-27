---
name: kinoclaw-swap-characters
description: "Replace a person in existing footage with a saved Character while the motion, camera and background stay, or keep one Character the same across shots made separately. Uses the KinoClaw tools."
---

# Swap or Keep Characters

| The user wants | Way |
| --- | --- |
| Another person in a finished clip, same movement and place | A: edit the clip |
| The same story with another hero, movement may differ | B: re-shoot from keyframes |
| A hero who does not change between new shots | Workflow `create-character`, then `build-film` |

Swap only people who agreed or who are invented. A recognisable public figure or someone's private video with another face is refused.

## 1. Look at the source
`extract_frames(video_url, mode="timeline")` and `load_image`. Write down for each shot: start and end, who is in it, how large the face is, what covers it, whether the person speaks. A cut inside the clip means two edits: split with `trim_video` first.

## 2. Prepare the replacement
`list_characters`, or `create_character(title, description, image_url?, generate_sheet=true)`. The outfit on the sheet is the outfit in the video: a second look needs a second Character. Similar build and hair length give the cleanest result, say so if they differ a lot.

## 3. Prove it on a still (cheap)
Take one frame per shot, `extract_frames(mode="single", at_seconds=...)`, and put the Character in:
`generate_image(image_url=<frame>, extras={"image_urls": ["c12"], "keep_faces": false}, prompt="Replace the man at the table with the woman from the reference. Same pose, camera, light and background.")`
Show the stills on `show_board` and get a yes. Likeness that fails on a still will not improve in motion.

## 4A. Edit the clip
1. Choose from `list_models(category="video")` a model whose `source_video` has `edit`. Check `max_source_seconds` and the size of the clip.
2. `estimate_generation(type="video", model, operation="edit", source_seconds, resolution, reference_images=1)`: many models charge the source seconds too.
3. Shortest shot first: `generate_video(model, video_urls=["m40"], operation="edit", image_urls=["c12"], label="shot 1", prompt="Replace the man in @Video1 with the woman from @Image1. Same motion, timing, camera, background and light. Nobody else changes.")`. Name the clip as `name_in_prompt` says; leave `duration` out.
4. Good: start the other shots together. Weak: way B for that shot.

## 4B. Re-shoot from keyframes
The approved still becomes `image_url` of `generate_video`, with the action, camera and length of the original shot in words. Closer framing holds a face better.

## 5. Put it back together
`merge_media(operation="merge_videos", video_urls=[...])` in the original order. The original sound: `render_html_video` with the new cut as a muted `<video>` and the old file as `<audio>`; `add_audio_to_video` takes audio files only. Lips follow the old words only if the edit kept the mouth: check with `watch_video(expected_speech=...)`.

`swap_video_characters` is the guided shortcut for one clip: it checks the source video's length against an edit-capable video model first, generates three preview frames (with `review=true`) and reports the estimated render credits; once approved, `update_video_workflow(action="render")` edits the source video (`operation="edit"`) with the Character and approved previews so motion, timing, and length are preserved. Pass `model` to choose a specific edit-capable model.

More: `get_workflow(name="swap-characters", topic="shot-cases")` covers profiles, crowds, speech, occlusion, checks and typical defects.
