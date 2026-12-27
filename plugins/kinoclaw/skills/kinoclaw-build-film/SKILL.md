---
name: kinoclaw-build-film
description: "Produce a cohesive multi-shot film (30 seconds to several minutes) with recurring characters: script, cast, keyframes, narration-first timing, pilot shot, batch shooting, sound, assembly, captions, and QA. Uses the KinoClaw tools."
---

# Build Multi-Shot Film

A film is many short shots that look like one piece. Continuity comes from shared anchors (one Character sheet, one location plate per place, one voice), never from luck. Work in stages and show the user each stage before the next one costs credits.

Longer than a minute or built around the user's own character: read `get_workflow(name="build-film", topic="long-character-video")` for the shot math and the budget table.

## Stage 0 — brief (free)
Confirm in one message: goal, platform and aspect ratio, total length, language, who appears, narrated or spoken on camera, final resolution. Skip questions the user already answered. If they said "just make it", pick sensible defaults and state them.

## Stage 1 — script and shot list (free)
1. `create_film_project(name, brief, character_ids?, target_duration_s)` — the project keeps script, shots, clips and approvals in one place and shows up in the Studio.
2. Write a logline and a shot list. One dramatic purpose per shot, 5-10 seconds each; a 90-second film is 9-12 shots.
3. Size every spoken line to its shot: about 2 words per second, 2.5 at most, with half a second of air before the first word and after the last (5 s: 8-10 words, 8 s: 13-15, 10 s: 16-19). A line ends on a full sentence.
4. Save with `update_film_project(id, logline, script, shots=[{id, prompt, duration}])` and show the plan together with a credit estimate (see Budget). Get a yes before paid work, unless the user already told you to go through.

## Stage 2 — cast, voice, locations
1. `list_characters` first. Missing character: follow `create-character` (one sheet per person; the user approves the likeness once).
2. One voice per speaker for the whole film: `search_voices`, then `update_character(id, voice_id)` so every line reuses it.
3. One location plate per recurring place: `generate_image` of the empty set in the film's aspect ratio. Reuse that exact image for every shot set there.

## Stage 3 — keyframes (storyboard)
1. One clean keyframe per shot with the same image model for the whole film: `generate_image(prompt, aspect_ratio, extras={image_urls: ["c..", "<location plate>"]})`.
2. Make the first keyframe, get it approved, then derive the others from the same anchors (Character sheet + location plate). The previous keyframe is only a composition hint, not the identity source.
3. No text, logos or captions inside keyframes: they are added in the edit.
4. Look at every keyframe yourself before showing the board: `load_image(image_urls=[...])`, up to 4 at a time, free. Check that the face matches the sheet, the place matches the plate, hands and props are right, and no stray text appeared. Redo only what fails.
5. Patch each shot with its `keyframe_url` (`update_film_project(shot_patches=[...])`), show the board (`show_board` with one tile per keyframe, labelled "Shot 1", "Shot 2", ...; marks come back per frame, redo only the marked ones), set `approvals: {storyboard: true}` after the user's yes.

## Stage 4 — narration first
For narrated films record the voice before any video: `generate_speech(text, character_id | voice_id)`. The answer lists every phrase with its start and end: give each shot the seconds from the start of its first phrase to the start of the next shot's phrase, and move cuts into the pauses, never into a word. If a phrase is longer than its shot, shorten the line or split the shot instead of speeding the voice up. Save the track as the project's `audio_url`; its word timings stay with it, so captions of the finished film need no new recognition.
For on-camera dialogue there are two ways: the video model speaks the line itself, or each line is recorded here in the voice of its speaker and goes to `audio_urls` of its shot. The second keeps one voice through the film (see `generate-video`, a recording to follow).

## Stage 5 — pilot shot, then the batch
1. Shoot one representative shot first (`generate_video` from its keyframe), resolve it with `check_job`, inspect it with `watch_video`. Show it. `show_board(mode="feedback")` with that one clip lets the user mark the spot and the moment to fix. Fix prompt, model or keyframe now, not after ten clips.
2. On a tight budget draft every shot on a draft-tier model at 480p, approve the cut, then re-shoot only approved shots on the final model.
3. Launch the remaining shots as one batch (see "Running a batch"). Keep the same model, resolution and aspect ratio for the whole film.
4. Inspect each clip before saving it to the project: face, hands, wardrobe, screen direction, spoken line (`watch_video(expected_speech=...)`). Re-shoot only the failed shot.
5. `update_film_project(shot_patches=[{id, clip_url}])` for every approved clip.

## Running a batch
Shots do not wait for each other, so never generate them one by one.
1. Call `generate_video` for every shot back to back (in parallel where the client can), each with a `label` such as "shot 3". Every call answers with its job `kN` within seconds and the clips render at the same time. The same goes for keyframes: `generate_image(..., label="keyframe 3")`.
2. Only truly dependent shots go in order: a shot that starts from the last frame of the previous clip has to wait for it.
3. Collect everything with one `check_job(job_ids=[...], wait_seconds=45)`. It answers when all jobs are finished or the time is up, says how many are done, and repeats each label. While some are still running, call it again with those ids; use the time in between to inspect the finished clips.
4. One failed job does not stop the rest: re-run only that shot, after reading its error. Temporary faults have already been repeated for you, up to three attempts; `moderation: ...` needs a rewritten prompt or another reference; the model stays the same for the whole film unless the user decides otherwise.

**After an interruption** (the chat was cut off, ids are lost): `list_jobs(state="running")` shows what is still being made and `list_jobs()` what has finished, with labels and file ids. Continue from there. Starting a shot again while its job is running pays for it twice.

## Stage 6 — sound
- Score: `generate_music(prompt, force_instrumental=true)` returns two variants; pick one with `listen_audio(brief=...)`.
- Accents: check `list_sound_effects` first (free shared library on the server); if empty or nothing matches, `generate_sound_effect` with an exact length.
- Do not stack an ambient bed over shots that already carry native location sound.

## Stage 7 — assembly and delivery
1. `assemble_film(id)` joins every shot that has a `clip_url`. With a narration track it replaces the shots' audio; pass `include_narration=false` when shots carry dialogue. The first shot sets the frame size; `video_fit` (`crop`, `pad`, `strict`) decides how a shot of another shape fits. Clips are joined whole; `mode="cut_end"` cuts each one to its planned `duration`, only when the user agreed to lose the ends.
2. Music under voice: `add_audio_to_video(video_url, audio_url, audio_mode="mix", added_volume=0.2)`.
3. Captions last: `add_subtitles(video_url, script=<exact script>)`; karaoke highlighting is on by default.
4. Final check with `watch_video(detail="normal", transitions=true, expected_speech=<script>)`, then `show_media`. Report what was made, what it cost in credits, and what can be revised shot by shot.

## Budget
`estimate_generation(items=[{label: "sheet", type: "character_sheet"}, {label: "keyframes", type: "image", model, count: 9}, {label: "shots", model, duration: 10, resolution: "720p", count: 9}, {label: "narration", type: "speech", characters: 1200}, {label: "score", type: "music"}])` is free and prices the whole film with the same numbers that charge it; never quote from memory. It also says whether the balance and the daily limit cover the plan and what is cheaper. Video is 85-95% of the total, so the model and resolution choice is the budget choice. Give the user two or three tiers (draft, standard, premium) and let them pick. A new account that has not topped up yet can run calls of up to 40 credits each, so plan short draft shots for it: lines above that limit come back with `over_call_limit`.

## Continuity rules
- Same Character sheet, same location plate, same image model, same video model across the film.
- Either references (`image_urls`) or frame pins (`image_url` / `last_frame_url`) in one `generate_video` call, never both.
- Wardrobe change = a named new state of the Character (a second sheet), not an overwrite.
- Keep approved keyframes and clips; revise by shot, never regenerate the whole film for one defect.
- Do not swap models silently after a failure: tell the user and offer the alternative.
