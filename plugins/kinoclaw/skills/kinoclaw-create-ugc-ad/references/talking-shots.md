# Talking shots that hold together

## A full prompt
> The woman from image 1, late twenties, freckles, loose brown hair, olive sweatshirt, sits on the edge of a bed in the room from image 3 and holds the steel cup from image 2 at chest height, label to the camera. Handheld phone video at arm's length, chest up, eye level, morning light from the window on the left. She lifts the cup a little on the word "here" and looks into the camera. Relaxed low voice, American English, a little fast, she says: "I pour it in here at seven. At noon it still burns my tongue." She closes her mouth and smiles. Quiet room sound, no music, no on-screen text.

Why it works: every reference has a role, one gesture tied to one word, the voice is described, the shot ends after the line.

## The same voice in every beat
- Repeat the description of the voice word for word in every prompt.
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
Talking beats are most of the total. Ways down that do not hurt: fewer beats, a hook as text over a product shot, a lower resolution for the pilot. A shorter pause is not a saving. An account without a top-up runs calls of up to 40 credits: choose short beats and a light model there.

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
