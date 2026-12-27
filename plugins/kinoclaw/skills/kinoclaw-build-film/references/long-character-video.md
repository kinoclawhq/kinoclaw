# Long video with the user's own character (60-120 seconds)

Use for requests like "make a 90-second video with my character". No model shoots 90 seconds of consistent footage in one take: the film is 9-12 shots of 5-10 seconds that share one Character sheet, one voice and one look.

## Decide the format first
| Format | What it is | Voice path | Shot length |
| --- | --- | --- | --- |
| Narrated story | The character acts, a narrator tells the story | `generate_speech` first, video without speech | 5-10 s, cut to the narration |
| Talking to camera | The character speaks on camera | The video model speaks each line (native audio, lip-sync) | 8 s per line works best |
| Mixed | Talking shots plus b-roll cutaways | Both | 8 s talking, 4-6 s b-roll |

Ask which one when the request does not say. Narrated is the most forgiving and the cheapest to revise.

## Shot math for 90 seconds
- Narrated: 200-220 words of narration (about 1,300 characters) → 9 shots × 10 s, or 12 shots × 7-8 s for a faster cut.
- Talking: 11-12 lines × 8 s, 13-15 words per line, every line ends on a full sentence.
- Keep one or two establishing shots without the character (location, object, title card): they are cheap and give the edit room to breathe.

## Step by step
| # | Step | Tools | Notes |
| --- | --- | --- | --- |
| 1 | Character | `list_characters` → `create_character(title, description, image_url=<photo>?, generate_sheet=true)` | One paid sheet. From a photo the face follows the photo; from a description the user approves the look. Returns `c...` |
| 2 | Voice | `search_voices` → `update_character(id, voice_id)`; own voice: `clone_voice(audio_url, consent=true, character_id)`; a voice nobody has: `design_voice` | Cloning needs the speaker's consent and a topped-up account |
| 3 | Plan | `create_film_project` → `update_film_project(shots=[...])` | Free. Show the shot list with the credit estimate |
| 4 | Location plates | `generate_image` once per recurring place | 1-3 images for the whole film |
| 5 | Keyframes | `generate_image(extras={image_urls: ["c..", plate]})` per shot | Same image model for all. First one approved before the rest |
| 6 | Narration (narrated format) | `generate_speech(text, character_id)` | The answer has every phrase with start and end: shot lengths and cuts come from it |
| 7 | Pilot shot | `generate_video(image_url=<keyframe>, duration, resolution, audio)` → `check_job` → `watch_video` | Approve look and motion on one shot |
| 8 | Remaining shots | `generate_video(label="shot N")` × N back to back → one `check_job(job_ids=[...], wait_seconds=45)` | Same model and settings. Inspect each, re-shoot only failures |
| 9 | Music | `generate_music(force_instrumental=true)` → `listen_audio` | Two variants per call |
| 10 | Assembly | `assemble_film(id)` → `add_audio_to_video(audio_mode="mix", added_volume=0.2)` | Narration replaces shot audio; `include_narration=false` for dialogue |
| 11 | Captions | `add_subtitles(video_url, script)` | Karaoke highlight by default |
| 12 | Final check | `watch_video(transitions=true, expected_speech=<script>)` → `show_media` | Report total credits spent |

## Two ways to hold identity in a shot
- **Keyframe as the start frame** (`image_url`): strongest control of framing, wardrobe and light. The identity is already baked into the approved still. Use for most shots.
- **Character as a reference** (`image_urls=["c.."]`): the model composes the shot itself and keeps the face from the sheet. Use for action that cannot start from a still, and only on multi-reference models (see `max_refs` in `list_models`).
One call takes one of the two, never both.

## Picking the video model
Read `list_models(category="video")`: it returns durations, resolutions, `max_refs`, native audio and credits per clip. Then `get_model_params` for the chosen one: its directing guide says what it is good and bad at.
- **Draft pass:** a model marked `draft: true` at 480p. Check blocking, pacing and line length for a fraction of the final cost.
- **Standard final:** a mid-priced 720p model with first-frame support and native audio.
- **Premium final:** 1080p on a flagship model, only for shots the user approved in draft.
- **Talking shots:** a model whose guide lists lip-synced speech; keep 8-second lines and one voice (`extras.voice`, `extras.voice_style` where supported).
- A real person's photo can be refused by some models: pass the Character sheet instead of the photo rather than retrying the same call. If it is still refused, suggest a model whose guide says it accepts photos and let the user decide.

## Budget
`total = sheet + plates + keyframes + shots × clip credits + voice + music`. Assembly, captions and QA are a small tail. Offer tiers computed from the live catalog, for example for 9 shots × 10 s:
- Draft: 9 × (draft model, 480p, 10 s)
- Standard: 9 × (mid model, 720p, 10 s)
- Premium: 9 × (flagship, 1080p, 10 s)
Get each tier from one `estimate_generation(items=[...])` call, state its total and the balance, and what the user gets at each tier. Start only the tier they chose. An account that has not topped up yet runs calls of up to 40 credits each: stay with short draft shots there and say that longer or sharper shots open after the first top-up, without prices or links.

## What usually goes wrong
| Symptom | Fix |
| --- | --- |
| Face drifts between shots | Derive every keyframe from the sheet, not from the previous clip. Re-shoot only the drifted shot |
| Wardrobe changes | Name the outfit in every prompt exactly as in the sheet; put the sheet first in `image_urls` |
| Line cut off or rushed | Fewer words, or a longer shot. Verify with `watch_video(expected_speech=...)` |
| Garbled on-screen text | Remove text from prompts; add it with `add_subtitles` or `render_html_video` |
| Shots do not cut together | Same location plate, same light direction, same model and resolution |
| Music fights the voice | `force_instrumental=true`, `added_volume` 0.15-0.25, no extra bed over native sound |
