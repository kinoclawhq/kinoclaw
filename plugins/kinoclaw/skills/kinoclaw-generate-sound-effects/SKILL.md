---
name: kinoclaw-generate-sound-effects
description: "Make Foley, ambience, risers, hits and interface sounds: choose between two takes by ear and one take of an exact length, write a physical prompt, put the sound on the right moment of the picture, and check it. Uses the KinoClaw tools."
---

# Generate Sound Effects

A sound effect answers one question: what does the viewer have to believe? List the moments first, then make only the sounds that carry them. Five good sounds beat twenty.

## 1. Spot the picture
Watch the cut (`extract_frames(mode="timeline")` and `load_image`, or `watch_video` when the moment matters to a tenth of a second) and write a short list:

| At | Moment | Sound | Length |
| --- | --- | --- | --- |
| 0.0-8.0 | Rainy street | Steady rain, distant traffic | loop |
| 3.4 | Door opens | Old wooden door, dry creak | 1.2 s |
| 7.1-8.0 | Cut to logo | Riser, then a soft low hit | 0.9 s |

A clip whose model already made its own location sound needs no second ambience on top.

## 2. Ready-made first
`list_sound_effects(query="whoosh")` is free. If it has what you need, use it as `sfx:<name>` in the `assets` of `render_html_video`. If it answers that nothing matches, generate.

## 3. Generate
`generate_sound_effect(prompt, duration_seconds?, loop?, title?)`

| You need | Pass | You get |
| --- | --- | --- |
| A sound with a free length, a choice by ear | nothing else | two takes, each already listened to and compared with the brief, with the times of its hits |
| A sound that fills an exact gap in the edit | `duration_seconds` (0.5-30) | one take of that length |
| A bed: rain, room tone, wind, a hum | `loop=true`, with `duration_seconds=10` | a loop without a seam |

Prompt: source, material, action, space, tail. In English, up to 450 characters when the length is exact. "A heavy oak door closes in a stone hallway, solid thud, iron latch click, two-second echo" works; "epic door sound" does not. Say what must not be there: "no music, no voices".

## 4. Put it on the moment
- **One sound at an exact time, or several sounds:** `render_html_video` with an `<audio>` element per sound. See the topic below.
- **A bed under the whole clip:** `add_audio_to_video(audio_mode="mix", added_volume=0.15)`. The track starts at zero and repeats until the picture ends, so this is for beds only: a door sound laid this way would slam again and again.

## 5. Check
Two-take effects arrive already checked: a take marked as not matching is replaced by a better prompt, not used anyway. For an exact-length effect call `listen_audio(media, brief)`. In the finished cut ask `watch_video` for the second at which the sound is heard and compare it with your list.

More: `get_workflow(name="generate-sound-effects", topic="sound-design")` has prompts by type, layering, levels and the placement code.
