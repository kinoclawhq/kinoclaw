# Talking shots that hold together

## A full prompt
> The woman from image 1, late twenties, freckles, loose brown hair, olive sweatshirt, sits on the edge of a bed in the room from image 3 and holds the steel cup from image 2 at chest height, label to the camera. Handheld phone video at arm's length, chest up, eye level, morning light from the window on the left. She lifts the cup a little on the word "here" and looks into the camera. Relaxed low voice, American English, a little fast, she says: "I pour it in here at seven. At noon it still burns my tongue." She closes her mouth and smiles. Quiet room sound, no music, no on-screen text.

Why it works: every reference has a role, one gesture tied to one word, the voice is described, the shot ends after the line.

## The keyframe carries the look
With an approved keyframe as `image_url` the clip opens on exactly that picture: the face, the clothes, the product and the room are already in it. The prompt then says only what moves, how the camera behaves, how the voice sounds and the line. The full prompt above is for a keyframe, or for a clip made from references.

## A recorded line
For a chosen voice, the user's own voice, or a presenter who returns in other ads.
1. `generate_speech(text, character_id)` for each shot, one file per line. Listen, fix the pronunciation now.
2. A model with `audio_input` in `list_models(category="video")`: it says how many files, how many seconds in total and how to name them.
3. Keyframe, sheet and product in `image_urls`, the line in `audio_urls`. In the prompt: "she says @Audio1 to the camera, then closes her mouth and smiles", with the name the model asks for.
4. The model follows the recording, it does not promise a copy: check every word with `watch_video(expected_speech=...)`. The words are right and only the sound differs: put the recording back with `add_audio_to_video(audio_mode="replace")` and look at the lips again. The words differ: another take, or a shorter line.

A sample for cloning is not a line: record the text of the shot first.

## The same voice in every shot
- Best: a recorded line in one voice for every shot, see above.
- Otherwise repeat the description of the voice word for word in every prompt.
- Models with a voice setting: the same `extras.voice` and `extras.voice_style` in every call. Only some have it, `get_model_params` says so.
- The voice still jumps: `change_voice` on the assembled cut, before music, gives one speaker with the same timing. Then put the sound back with `add_audio_to_video(audio_mode="replace")` and look at the lips once more.

## Product in hands
| Problem | Fix |
| --- | --- |
| The label melts | Hold it still and frontal; the close-up is a separate shot from a real photo |
| Size is wrong | "As tall as her palm", "fits in one hand" |
| Opens or pours by itself | One action per shot, or cut from "before" to "after" |
| Fingers through the object | Another take with a simpler grip: "holds it from below with one hand" |

## Cutaways
They cover joins, show what words cannot, and are cheap:
- the product photo with a slow push-in: `render_html_video` or `stitch_clips` with an image for 2 seconds;
- a silent 4-second clip from a product keyframe, `audio=false` where the model allows;
- the user's own footage, cut with `cut_and_reframe_video`.

The voice goes on under a cutaway: build that part in `render_html_video`, where the talking clip gives the sound and the cutaway lies over the picture.

## Budget
Talking shots are most of the total. Ways down that do not hurt: fewer shots, a hook as text over a product shot, a lower resolution for the pilot. A shorter pause is not a saving. An account without a top-up runs calls of up to 40 credits: choose short shots and a light model there.

## What usually goes wrong
| Symptom | Fix |
| --- | --- |
| The last word is cut | Two words less, "she closes her mouth" at the end of the prompt |
| Speaks too fast | The line is too long for the clip |
| Wrong accent or language | Name language and region before the quote |
| Reads a dash or a bracket | Periods and commas only |
| Looks like a commercial | Remove "professional", "cinematic", "studio"; add the phone, the room, uneven light |
| Refused because of a real face | The Character sheet instead of the photo |

## Before it runs
The presenter is invented: no "I have used it for three years", no fake customer review. Say what the product does and what can be checked. Many platforms ask to mark generated people; tell the user, the choice and the label are theirs.
