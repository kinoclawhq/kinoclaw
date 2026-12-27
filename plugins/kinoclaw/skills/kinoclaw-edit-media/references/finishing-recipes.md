# Finishing recipes

## What an edit does to the file
- Joins, trims, captions and audio mixes come out as MP4 at 30 fps with the long side of up to 1920 pixels. A 4K source gets smaller. That is why upscaling and a higher frame rate are the last steps.
- Every edit encodes the picture again. Do several things in one call where a tool can: ranges, crop and captions in `cut_and_reframe_video`; images and clips in `stitch_clips`.
- The source stays. Go back to the approved ID and not to the last file.

## Sound
| Task | Call |
| --- | --- |
| Music under a video that speaks | `add_audio_to_video(audio_mode="mix", track_type="music", original_volume=1, added_volume=0.2)` — music fades cleanly at the edges and loops if shorter |
| New narration instead of the sound | `add_audio_to_video(audio_mode="replace")` (or `track_type="voice"`): plays once from `start_delay_seconds` (default 0) with no fade-in, no fade-out, and no looping |
| Narration starting at second 4 | `add_audio_to_video(audio_mode="mix", track_type="voice", start_delay_seconds=4)` or `stitch_clips(..., audio={"url": ..., "start_delay_seconds": 4, "track_type": "voice"})` |
| Several voices and SFX at exact times | `render_html_video` with one `<audio data-start>` per sound |
| Quiet the original, keep it | `mix` with `original_volume=0.3` |
| Remove the sound | `stitch_clips(clips=[{"type": "video", "url": "m1", "include_audio": false}])` |
| Clean a noisy recording | `isolate_audio` gives audio. Back under the picture with `replace`: the length is the same |
| Another voice, same timing | `change_voice`, then `replace`; before music is mixed in |

`added_volume` is one level for the whole length: the music does not get quieter under words by itself.

## Recipes
**Intro, main video, outro.** `merge_media(operation="merge_videos", video_urls=[intro, main, outro], canvas_video_index=1, video_fit="pad", pad_color="#101010")`.

**Slideshow with a voice.** Record the voice, take the times of its phrases, `stitch_clips(clips=[{"type": "image", "url": "m1", "duration_seconds": 4.2}, ...], audio={"url": "<voice>"})`. The sum of the durations equals the length of the voice. Up to 25 clips.

**Horizontal to vertical.** One subject: `cut_and_reframe_video` with `crop` and `focus_x`. The whole picture matters: `pad`. `scale_video` is for exact pixels of a file that already has the right shape.

**Logo in the corner.** A transparent PNG: `overlay_images(overlays=[{"image_url": "m9", "position": "top_right", "width_percent": 12, "margin_px": 40}])`. A logo on white: `remove_background` first.

**Presenter over another background.** `remove_background(type="video")` gives a WebM with transparency for clips under 30 seconds; put it over the scene in `render_html_video`. For an editor outside: `output_format="mov_proresks"`.

**Speed change & slow motion.** Quick speed ramp or time-lapse (0.25x-4x, preserves voice pitch): `trim_video(video_url, speed=1.5)` or per-clip `speed` inside `stitch_clips`. For silky AI-interpolated slow motion without stutter: `trim_video` to the moment, then `increase_frame_rate(slow_motion=true, num_frames=3)`.

**60 fps delivery.** Last step on the finished cut: `increase_frame_rate(target_fps=60, use_scene_detection=true)`, so that frames on both sides of a cut are not mixed.

**4K delivery.** Last step: `upscale_video(upscale_factor="2")`. A soft or compressed source: the default model; a clean clip: `model="kie_video_upscale"`. Check ten seconds before the whole film. Open after the first top-up.

**GIF under a size limit.** `convert_video_to_gif(media, from, duration, width=480, fps=12, max_mb=8)`: up to 30 seconds; a short piece without fast motion is lighter than a lower width.

**Captions with the right names.** `add_subtitles(video_url, script=<exact text>)`: the times come from the speech, the spelling from the script.

## Check by numbers
Expected length = the sum of the parts. Compare it with the answer of the tool; a difference of more than 0.2 s means a part is missing or was cut. Then the frame: `extract_frames(mode="timeline")` over the joins. Then `watch_video(transitions=true)`.

## What usually goes wrong
| Symptom | Fix |
| --- | --- |
| Bars or cut heads after a join | `video_fit` and `canvas_video_index` |
| Captions twice | The source had burned-in captions: caption only the parts without |
| Voice faded or looped by mistake | Pass `track_type="voice"` (music files fade/loop by default; voice files do not) |
| Text is soft | It was added before the upscale of a small file, or the source is small: enlarge first, then add the text in the last render |
| "Not a video" or "expected music, audio" | A video was passed as the audio track: take the sound in `render_html_video`, or `isolate_audio` |

Renders are jobs: several independent edits start together, `check_job(job_ids=[...], wait_seconds=45)` collects them. For the order of a large project see `get_workflow(name="kinoclaw", topic="jobs-and-recovery")`.
