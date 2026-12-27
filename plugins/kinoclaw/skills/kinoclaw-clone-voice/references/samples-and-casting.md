# Samples, casting and keeping a voice

## Ask the speaker for this
Send the user a brief they can forward:
> Record 40-60 seconds on a phone, 20 cm from your mouth, in a room with curtains or a bed. No music, no other people. Speak the way you want the videos to sound: tell what you did yesterday, or read a page as if to a friend. Do not whisper, do not act. Send the original file.

Then the file goes to the library (see `get_workflow(name="kinoclaw", topic="files-and-library")`).

## Judge the sample before paying
`listen_audio(media, question="One speaker? Music, echo, noise, clipping? At which seconds?")`

| Finding | Do |
| --- | --- |
| Noise, a fan, music under the voice | `isolate_audio`, then listen again: heavy cleaning leaves metal in the voice, and the clone learns it |
| Echo of a kitchen or a hall | Ask for a new recording, cleaning does not remove a room completely |
| A second voice | Cut to the clean part. Video: `trim_video`. A recording: ask for a new one |
| Under 10 seconds | Ask for more |
| Monotone reading | The clone will be monotone: ask for a story, not for a page |

## Which way to clone
- **One recording is all there is,** or the person cannot record on request: the default way. Direct it with `emotion`, `speed`, `pitch`.
- **The voice has to act or speak other languages:** `provider="google"`. The same adult reads one consent sentence aloud, word for word. Call without `consent_audio_url` to get the sentence in the needed `language`; that call is free. A synthetic voice as a sample is refused.

Both need the clear consent of the speaker. "It is for a joke" or "he will not mind" is not consent. For a public figure offer `design_voice`: a new voice with the general qualities the scene needs, not a copy.

## Compare the clone
1. `generate_speech` with the exact words of ten seconds of the sample.
2. Listen to both: `listen_audio(media=<clone>, brief="A man of about forty, warm, low, slight rasp, unhurried")`. Describe the sample in the brief, then ask what differs.
3. The user decides whether it is them. They hear it better than any tool.

A default clone lives only if it speaks: use it within 7 days. After approval record a real line at once.

## Descriptions for design_voice
| Weak | Works |
| --- | --- |
| "Nice female voice" | "A woman of about thirty, warm alto, a light Irish accent, speaks a little fast, smiles with her voice, as if telling news to a friend" |
| "Old wizard" | "A man over seventy, thin dry voice with a crackle, slow, precise consonants, amused, sits in a small library" |
| "Robot" | "A calm neutral voice, very even rhythm, soft attack, no breath, as an announcement in an empty station" |

- `preview_text` is a line from the project, in its language, with the emotion it will need. A greeting tells nothing.
- Change one thing per round: age or pace or mood. The three variants already differ in the rest.
- Bind the winner to the Character while saving: `design_voice(action="save", voice_id, name, character_id)`. Do it in the same session: unsaved variants are gone in 24 hours.

## One voice over a finished film
When each generated clip speaks in its own voice, `change_voice(audio_url=<the assembled film>, voice_id=<a voice marked with *>)` gives one narrator with the same words and timing. It takes the ready voices marked with `*` in `search_voices`, not clones, up to 10 minutes. Everybody in the recording gets the same voice, so split a dialogue by speaker first. The music under the voice suffers: change the voice before the music is mixed in.

## Credits
`estimate_generation(items=[{"type": "voice_design"}, {"type": "voice_clone", "model": "google/voice-clone"}, {"type": "voice_change", "source_seconds": 45}])`. Cloning and design are closed until the first top-up of the account: a ready voice from `search_voices` with a good style note is the way there.
