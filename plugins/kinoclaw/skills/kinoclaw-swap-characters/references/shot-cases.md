# Hard shots and how to judge a swap

## By kind of shot
| Shot | Chance | How |
| --- | --- | --- |
| Medium, facing the camera, slow | High | Way A at once |
| Close-up, speaking | Medium | Way A on a short part first; otherwise a new talking shot (`generate-video`) |
| Profile, turn of the head | Medium | A sheet with side views (`generate_sheet=true`), not a single photo |
| Hands or an object in front of the face | Low | Cut around it, or re-shoot |
| Fast action, dance | Medium | Way A keeps the motion; expect a softer face |
| Wide shot, a small figure | High for clothes | The face does not matter: describe clothes and hair only |
| Two people | Medium | Name the one to change by place and clothes: "the man on the left in the blue shirt". One person per pass |
| Mirror, window, screen with the person | Low | Say it in the prompt, look at the reflection in the check |

## Limits come from the catalog
`source_video` in `list_models` gives for each model `max_videos`, `max_source_seconds`, sometimes `min_source_seconds`, and `name_in_prompt`. Before a paid call:
- longer clip: `trim_video` into shots, always at a real cut;
- small or slow file refused before the start: `upscale_video` or `increase_frame_rate`, the refusal says which.

## Prompt for an edit
One sentence for the change, one for what stays, one for what must not appear.
> Replace the courier in @Video1 with the woman from @Image1, in her grey coat from the sheet. Keep his walk, the parcel, the camera, the rain and the street exactly. No other people, no text.

Do not describe the whole scene again: the model takes that as a request to rebuild it. Do not add a second change ("and make it night"): that is a second pass on the result.

## Judge it
Put frames side by side: the same `at_seconds` from the source and from the result, `load_image(image_urls=[...])`. Then `watch_video(media, question=...)` with these points:
1. The face at the start, in the middle and at the end: the same person?
2. The first and the last half second: does the old person show through?
3. Hands on objects, feet on the ground.
4. Anything in the background that moved or vanished.
5. Hair and clothes when the head turns.

## Defects
| Symptom | Fix |
| --- | --- |
| The face is between the two people | Put the Character first in `image_urls`; add "completely replace, nothing of the original face" |
| The clothes of the old person stay | Name both: "instead of the blue shirt, the grey coat" |
| The background was redrawn | Shorter prompt, only the change; or another model with `edit` |
| Good until a turn | Cut before the turn and re-shoot the rest from the last good frame |
| Skin or light does not match the scene | Name the light of the scene in the still, approve it again, then edit |

After two failed passes on one shot offer the choice: keep it as is, cut it shorter, or a new shot with the Character.

## Order of a longer job
Stills for all shots, approval, one pilot edit, then all remaining edits back to back with labels and one `check_job(job_ids=[...], wait_seconds=45)`. Keep a table "shot, source, still, result, verdict": after an interruption `list_jobs` fills it again. New accounts: work on source videos with heavy models opens after the first top-up.
