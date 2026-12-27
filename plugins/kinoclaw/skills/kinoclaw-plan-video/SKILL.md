---
name: kinoclaw-plan-video
description: "Plan a video before spending credits: format, 2-3 concept directions, shot-by-shot list with spoken word budgets, asset checklist, a credit estimate in tiers, and user sign-off. Uses the KinoClaw tools."
---

# Plan Video

Planning is free. A plan the user approved saves more credits than any model choice.

## 1. Clarify the brief
Confirm only what is missing: goal and audience, platform and aspect ratio (`9:16`, `16:9`, `1:1`, `4:5`), total length, language, who or what appears (their footage, product photos, a saved Character), narrated or spoken on camera, deadline for quality (draft to react to, or a finished piece). If the user said "just do it", choose defaults and state them in one line.

## 2. Propose 2-3 directions
One line each, your recommendation first, each with its format (narrated story, talking head, product montage, motion-graphics explainer). Skip this when the user already described the video.

## 3. Build the shot list
Shots of 4-10 seconds. For each: 
| Field | Example |
| --- | --- |
| Purpose | Hook: show the problem |
| Picture | Medium shot, slow push-in, Mira at the bakery door, blue hour |
| Source | AI video from keyframe / HTML motion card / user footage |
| Spoken line | "The first snow always arrives on a Tuesday." |
| Sound | Narration + street ambience, music from shot 2 |
| Seconds | 6 |

Word budget for speech: about 2 words per second and never above 2.5, counted on the shot minus a second (half a second of air before the first word, half after the last). Count the words of every line before showing the plan: a line over its budget is rewritten now, while it is free. Japanese and Chinese: about 7 characters per second.
| Shot | Words |
| --- | --- |
| 5 s | 8-10 |
| 8 s | 13-15 |
| 10 s | 16-19 |
| 30 s of narration | 65-70 |
| 60 s | 130-145 |
| 90 s | 200-220 |

Structure that works for short pieces: hook in the first 2 seconds → problem or desire → turn (product, idea, character choice) → proof or payoff → closing line or call to action.

## 4. Inventory assets
`list_characters`, `search_assets` (logos, product photos, earlier clips), `get_theme` for brand colours and fonts, `search_voices` for the narrator (`design_voice` when the brief describes a voice nobody has). List what exists and what must be made: Character sheet, location plates, keyframes, voice, music.

## 5. Estimate credits in tiers
Call `estimate_generation(items=[...])` once per tier (draft / standard / premium), one line each for the character sheet, keyframes, shots, voice and music. Show the totals side by side with the balance it returns; its `cheaper_options` are the first thing to offer when a tier does not fit. Video is most of the total; a 480p draft pass of every shot usually costs less than one premium shot and prevents re-shoots.

## 6. Sign-off
Summarise: format, length, shot count, models, total credits for the chosen tier, and what the user will see first (the Character sheet, the first keyframe, the pilot shot). Start paid work after a yes. For a multi-shot piece continue with `build-film`; for a single clip with `generate-video`.

More: `get_workflow(name="plan-video", topic="worked-plan")` has a full 30-second plan with its estimate, which production fits which request, the points where the user decides and a check of the plan.
