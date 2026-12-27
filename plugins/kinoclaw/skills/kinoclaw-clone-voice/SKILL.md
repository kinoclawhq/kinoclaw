---
name: kinoclaw-clone-voice
description: "Give a project its own voice: clone a consenting speaker from a recording, or design a new voice from a description, hear it, bind it to a Character and speak with it. Uses the KinoClaw tools."
---

# A Voice of One's Own

| The user has | Do |
| --- | --- |
| A recording and the speaker's consent | Clone, below |
| Only an idea of how it should sound | Design, below |
| A recording that must keep its read but change the voice | `change_voice` (workflow `edit-media`) |

Cloning and design are open after the first top-up of the account.

## Clone
**Consent comes first.** `consent: true` states that the speaker agreed. Never clone a third person or a public figure without it.

1. **Sample.** One speaker, no music, a dry room, the manner you want back: a clone repeats the energy of its sample. 30-60 seconds is a good length, 10 is the minimum. Noise or music: `isolate_audio` first. Audio and video both work.
2. **Choose the path.**
   | | `provider="minimax"` (default) | `provider="google"` |
   | --- | --- | --- |
   | Recordings | one, 10 s to 5 min | a sample (the first 30 s are used) and the consent sentence read aloud by the same adult |
   | Directed by | emotion, speed, pitch | plain words in `extras.style` |
   | Kept | speak with it once within 7 days | a year without use |
3. **MiniMax:** `clone_voice(audio_url, name, consent=true, preview_text?, character_id?)`. `preview_text` returns a sample to listen to.
4. **Google:** call `clone_voice(audio_url, name, consent=true, provider="google", language="en")` without `consent_audio_url`. It answers with the sentence to read and charges nothing. Give the user that sentence word for word, get the recording, call again with `consent_audio_url`.
5. **Speak:** `generate_speech(text, voice_id)`, or `character_id` when it is bound. Then compare with the sample by `listen_audio`.

## Design
1. Describe a person: age, gender, timbre, accent, pace, mood, where they are. "A man in his sixties, low and dry, a slight Scottish accent, talks slowly as if by a fire."
2. `design_voice(description, preview_text)`: the line in the language of the project, up to 300 characters. Three variants come back as audio files.
3. Let the user listen and pick one. `show_board(title="Pick a voice", multi=false, items=[...])` with the three files.4. `design_voice(action="save", voice_id, name, character_id?)` keeps the chosen one, free. The others are deleted, unsaved ones after 24 hours.
5. None fits: change the description where it missed, do not repeat it.

`delete_voice(voice_id)` removes a voice for good, only when the user asks.

More: `get_workflow(name="clone-voice", topic="samples-and-casting")` has the recording brief to send to the speaker, how to compare a clone with its sample, voice descriptions that work and what to do when a voice misses.
