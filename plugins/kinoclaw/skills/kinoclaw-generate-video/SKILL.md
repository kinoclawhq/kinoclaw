---
name: kinoclaw-generate-video
description: "Generate, animate, or extend AI video clips: choose the model from the live catalog, prepare a keyframe or references, direct one shot per call, draft before the final take, handle talking shots, and verify the result. Uses the KinoClaw tools."
---

# Generate Video

## Core principles
- **Image first.** A keyframe or a Character sheet gives far stronger consistency than text alone. Text-only is for landscapes, abstract motion and quick tests.
- **One shot per call.** One continuous action, one camera move. A sequence is several calls joined in the edit.
- **No text in the prompt's picture.** Video models garble typography: shoot clean and add titles and captions with `add_subtitles`, `overlay_images` or `render_html_video`.
- **Draft, then final.** Prove framing and motion on a low-credit take before spending on the final model.

## 1. Pick the model from the live catalog
`list_models(category="video")` returns for every model: `durations`, `resolutions`, `max_refs`, first/last-frame support, native audio, `draft`, and `credits` per clip. Then `get_model_params(model)` for the schema and the directing guide (best for / avoid for / prompting tips). Never rely on a remembered model ID or price.

| Task | What to look for |
| --- | --- |
| Animate one approved still | First-frame support; pass `image_url` (+ `last_frame_url` for a controlled ending) |
| Recurring character, model composes the shot | `max_refs` ≥ 2; pass `image_urls=["c..", ...]` |
| Character talks on camera | Guide mentions lip-synced speech; `audio=true`; 8-second lines |
| Character talks in a chosen or own voice | `audio_input`: the line from `generate_speech` goes to `audio_urls` |
| Long single take | A model whose `durations` reach 20-30 s |
| Storyboard or blocking test | `draft: true`, 480p, 4-5 s |
| Change or continue a finished clip | `source_video` lists the operation; pass `video_urls` and `operation` (section 6) |
| Final hero shot | 1080p flagship, after the draft is approved |
| The user names a model | Use it; say so if it cannot do what was asked |

Without a `model` the server picks a default (a multi-reference model when references are passed). Name the model you chose in your answer.

## 2. Prepare inputs
- **Start frame:** `image_url` = a library ID (`m...`) or a link. The clip opens on exactly this picture. Make it with `generate_image` in the clip's aspect ratio.
- **References:** `image_urls` = Character IDs (`c...`) and images (location plate, product, style). Order matters: identity first.
- **A recording to follow:** `audio_urls` = a voice line or music, on models with `audio_input` in `list_models` (number of files, total seconds, the name to use in the prompt). The recording steers lips and rhythm; check the words with `watch_video(expected_speech=...)`. With `not_with_frames` the keyframe goes into `image_urls`, not `image_url`. To put sound on a finished clip use `add_audio_to_video`.
- **One mode per call:** references or frame pins, never both. `last_frame_url` needs `image_url`.
- A model that only animates a start frame refuses text-only calls: generate a keyframe first.

## 3. Write the prompt
One paragraph in this order: subject and outfit (as worded in the Character description) → action in order → camera (size, move, speed) → setting and light → style → sound. Example:

> Mira, short silver hair, sand-coloured trench coat, walks out of the bakery holding a paper bag, stops and looks up at the first snow. Slow push-in from medium to close-up, eye level. Narrow street at blue hour, warm window light from the left. Naturalistic, shallow depth of field, 35mm. Soft street ambience, distant tram bell, no music.

- Spoken line: put it in quotes inside the prompt, plain words with periods and commas only. About 2 words per second, half a second of silence at the end: 5 s is 8-10 words, 8 s is 13-15, 10 s is 16-19.
- Models with a voice option: keep one voice for the whole piece through `extras.voice` and `extras.voice_style`.
- Say what must not change ("same coat, same hairstyle, no extra people") rather than listing generic negatives.

## 4. Submit and wait
`generate_video(prompt, model, image_url | image_urls, duration, aspect_ratio, resolution, audio)` returns a job `k...`. Show progress with `show_media(job_id)`; resolve with `check_job(job_id, wait_seconds=45)` (or `job_ids` for a batch) when the next step needs the file. Independent shots: start them all back to back with a `label` each, they render at the same time. A job ID alone is not a finished clip. Several takes of one shot (models, seeds, prompts): open `show_board` with one item per job right after launching them; tiles fill in as the takes finish and the user ticks the ones to keep.
- Settings are checked against the catalog before anything starts: a refusal names the parameter and what it can be, and costs nothing. Fix that parameter and call again.
- Temporary faults are repeated for you on the same model, up to three attempts. "attempt 2 of 3" or "second route" in `check_job` means the clip is still being made: keep waiting. The credits do not change.

## 5. Longer than one clip
- **Chain:** `extract_frames(video_url, mode="single", position="last")` → pass that frame as `image_url` of the next shot with the next action. The cut is invisible.
- **Seamless loop or steady talking head:** use the same image as the first and the last frame of each shot.
- **Continue the motion itself:** `operation="extend"` (section 6) when a still last frame is not enough: speech, dance, a moving camera.
- **Sequence of different shots:** generate each from its own keyframe, join with `merge_media(operation="merge_videos")`, `stitch_clips` or a Film project (`build-film`).

## 6. Work from a finished video
`generate_video(prompt, model, video_urls=["m.."], operation=...)`. Only models with `source_video` in `list_models` do this, each with its own operations and length limits.

| operation | What it does | Prompt |
| --- | --- | --- |
| `edit` | Changes the clip and keeps its length and frame shape. Leave `duration` out | Name the change, then what stays: "Replace the red coat with a navy raincoat. Same person, motion, camera, background and light." One change per call |
| `extend` | Continues the clip for `duration` seconds. The result is only the new part: join it to the source with `merge_media` | Only what happens next, starting from the last moment |
| `reference` | A new clip that borrows motion, camera or style | The new subject and scene, and what to take from the video |

- Estimate first: `estimate_generation(type="video", model, operation, source_seconds, duration, resolution)`. Many models charge the seconds of the source as well, so cut the needed part with `trim_video` before an edit.
- Name the clip in the prompt the way `source_video` gives it in `name_in_prompt` (`@Video1`, `Video1`), images the same way (`@Image1`). A prompt without the name or the operation gets it added in front.
- One operation per prompt. With `reference`, describe the new shot and avoid "replace", "remove" and "continue": models read these as an edit or an extension.
- The source: MP4 or MOV, 24-60 fps. Too small or too slow a clip is refused before the start, free of charge: `upscale_video`, `increase_frame_rate`.
- `image_urls` adds a person, product or outfit to put into the clip. Start and end frames do not combine with `video_urls`.
- Replacing a person with a saved Character: `operation="edit"` with the Character in `image_urls`, step by step in workflow `swap-characters`. A new background: `remove_background`. A different frame shape or order of moments: `cut_and_reframe_video`, no generation needed.
- Inserting a new scene in the middle: cut the clip in two with `trim_video`, generate the shot from the last frame of the first half, join the three with `merge_media`.

## 7. One prompt on several models: when and how
Worth it for a hero shot, for the first clip of a long series, or when the user cannot choose between looks. Not for every shot: choose once, then keep that model for the whole piece.

1. Take 2-4 models that all support the same duration, aspect ratio and inputs (`list_models(category="video")`). Compare at the lowest resolution they share.
2. `estimate_generation(items=[{label, model, duration, resolution, aspect_ratio}, ...])`: show the total and wait for the user's yes.
3. Call `generate_video` once per model, back to back, with the same prompt and inputs and `label` = the model name. They render at the same time. There is no separate comparison tool for video; `compare_models` is for images.
4. Collect with one `check_job(job_ids=[...], wait_seconds=45)`, watch each clip with `watch_video` using the same question, and show them side by side with one line on each: motion, identity, light, credits.
5. The user picks. Re-shoot the winner in the final resolution.

If one of them fails, report it and compare the rest. Do not put another model in its place unless the user asks.

## 8. Check before delivering
`watch_video(media, question, expected_speech?)` — the tool actually watches and listens. Check identity, hands, object contact, the spoken line and the ending frame. Then `show_media`.

## When a shot fails
| What happened | Do this |
| --- | --- |
| `moderation: ...` | The provider refused the content; the credits are back and nothing is repeated. Read the reason and rewrite the prompt or replace the reference. The same call will be refused again |
| Refused: real person or public figure | Use a Character sheet instead of the raw photo. Never retry the same call unchanged |
| Refused before the start: `duration: ...`, `aspect_ratio: ...` | Pass one of the values the answer lists. Nothing was charged |
| Refused: the account has not topped up and the call is above its per-call limit | Offer a shorter or lower-resolution draft; say larger shots open after the first top-up on the account page, without prices or links |
| Motion is wrong | Rewrite the action as two or three ordered beats; shorten the clip |
| Face or outfit drifted | Regenerate from the keyframe; put the Character first in `image_urls` |
| Speech rushed or cut | Fewer words or a longer duration |
| Job failed after all attempts | Credits are returned automatically. Tell the user what the error says; a new start later is fine for a temporary fault. Another model only if the user chooses it: name one or two that fit and what they cost |

## Finishing touches (separate tools)
`upscale_video` (sharper, up to 4K), `increase_frame_rate` (smooth or slow motion), `trim_video`, `scale_video` (reframe for another platform), `add_audio_to_video`, `add_subtitles`, `convert_video_to_gif`.

Limits of every model in one table: `get_workflow(name="kinoclaw", topic="model-limits")`.
