# Checking a result before the user sees it

A job that finished is not yet a good result. Look at it, name the defect, fix that spot.

| Result | First, free | Then, paid |
| --- | --- | --- |
| Picture | `load_image` | none needed |
| Clip without speech | `extract_frames(mode="timeline")` and `load_image` | `watch_video(question=...)` |
| Clip with speech | the same | `watch_video(expected_speech="<the line>")` |
| Finished edit | the same | `watch_video(transitions=true, expected_speech="<script>")` |
| Voice, music, effect | the length and the phrases in the answer | `listen_audio(brief=...)`; a repeated question about the same file is free |

`watch_video` and `listen_audio` take files of up to 10 minutes. For a longer one check the parts that changed.

## Ask a question that can be answered
Weak: "Is this good?" Strong: "At which second does her left hand leave the cup, and does the cup keep its shape?" List what must be true and ask for the times where it is not:
- **Identity:** face, hair, outfit, the same as on the sheet.
- **Bodies and objects:** hands, fingers, contact with things, nothing appears or melts.
- **Motion:** direction, speed, the camera move that was asked for, a clean last frame.
- **Speech:** every word, no cut at the end, lips and sound together, the right language.
- **Text:** letter by letter.
- **Edit:** no black or repeated frames, no jump at the joins, music under the voice.

`detail="frame_by_frame"` is for one short moment (a hand, a morph), not for a whole film. Trim that moment first.

## What to do with a defect
| Defect | Cheapest fix |
| --- | --- |
| One spot of a picture | `edit_image_region`, everything else stays |
| A bad second at the start or end of a clip | `trim_video` |
| One bad shot in a film | Re-shoot that shot and assemble again |
| A wrong object in a good clip | `generate_video(operation="edit")`, one change |
| A misheard name in captions | The exact text in `script`, no new video |
| A wrong word in a voice line | Record that phrase again, not the whole script |

Two failed attempts on the same defect mean the method is wrong: change the shot, the reference or the tool, or show the user the choice. When you deliver, say what is still not perfect.
