---
name: kinoclaw-edit-media
description: "Edit existing video, audio, and images non-destructively: trim, resize/pad, crop, merge, mix audio, stitch slideshows, burn logos or captions, extract frames, remove backgrounds, clean audio, upscale, and make GIFs. Uses the KinoClaw tools."
---

# Edit Existing Media

Every edit creates a new library asset (`m...`) and never overwrites the original.

## Tool selection
| Task | Tool |
| --- | --- |
| Cut a time range or change speed (0.25x-4x) | `trim_video(video_url, start_time?, end_time \| duration?, speed?)` |
| Several ranges of one video, reordered, reframed, captioned: one render, one charge | `cut_and_reframe_video(video_url, segments=[{start, end, framing?, focus_x?}], width?, height?, captions?)` |
| Resize, crop, or pad video (e.g. 16:9 -> 9:16) | `scale_video(video_url, width, height, mode="crop"\|"pad")` |
| Crop still image by pixels or ratio | `crop_image(image_url, x?, y?, width?, height?, aspect_ratio?)` |
| Join videos or audio files end to end | `merge_media(operation="merge_videos"\|"merge_audios", video_fit?, canvas_video_index?)` |
| Replace or mix audio onto video | `add_audio_to_video(video_url, audio_url, audio_mode="replace"\|"mix", track_type?, start_delay_seconds?)` |
| Assemble images + clips + per-clip speed + optional audio | `stitch_clips(clips=[...], audio?)` |
| Burn 1-8 transparent PNG logos/watermarks | `overlay_images(video_url, overlays=[...])` |
| Burn baseline-locked karaoke or plain captions | `add_subtitles(video_url, style="karaoke"\|"clean"\|"reels"\|"word"\|"plain", position?, accent_color?, script?)`; speech whose timings are already known is not recognized again |
| Extract 1 or up to 12 still frames | `extract_frames(video_url, mode="single"\|"batch", ...)` |
| See a whole video as one picture | `extract_frames(video_url, mode="timeline")`, then `load_image` |
| Convert video clip (<=30s) to GIF | `convert_video_to_gif(media, from?, duration?, width?, fps?, max_mb?)` |
| Word-timed transcript | `transcribe(audio_url \| video_url, word_timestamps=true)` |
| Remove background from image or video (alpha WebM/ProRes) | `remove_background(media_url, type="image"\|"video")` |
| Clean voice from noise or music | `isolate_audio(audio_url)` |
| Same words and timing in another voice | `change_voice(audio_url, voice_id)`, then `add_audio_to_video(audio_mode="replace")` |
| Sharpen or upscale video to 1080p/2K/4K | `upscale_video(video_url, ...)` |
| Smoother motion (24 -> 48/60 fps) | `increase_frame_rate(video_url, ...)` |
| Upscale a still to 2K/4K/8K | `upscale_image(image_url, extras={"image_size": "4K"})` |
| Split an image into editable transparent layers | `split_image_layers(image_url, layer_names?)` |

## Frame size when joining
An edit keeps the frame size of its source. When clips differ, one of them sets the size: the first by default, or `canvas_video_index` (for intro + main + outro pass 1, the main video). `video_fit` decides what happens to the others: `crop` fills the frame and cuts the edges, `pad` keeps the whole picture with bars in `pad_color`, `strict` refuses to join different sizes. Use `pad` when text or faces are near the edges.

## Recommended order
1. Trim / cut segments first; several ranges of one video go into a single `cut_and_reframe_video` call.
2. Scale / reframe to target aspect ratio (`pad` preserves full content; `crop` centers on subject).
3. Join clips (`merge_media` / `stitch_clips`), then mix audio (`add_audio_to_video`).
4. Burn logos (`overlay_images`) and captions (`add_subtitles`) last so graphics render sharp at final resolution.
5. Upscale or raise the frame rate only on the final cut: a join or a caption render after it brings the picture back to 1920 pixels and 30 fps. For a cut with several shots pass `use_scene_detection=true` to `increase_frame_rate`.
6. Verify final output with `watch_video`, then show it with `show_media`.

More: `get_workflow(name="edit-media", topic="finishing-recipes")` has sound under a picture, slideshows, logos, cutouts, slow motion, 4K, GIF limits and typical defects.
