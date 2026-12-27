---
name: kinoclaw-generate-voiceover
description: "Synthesize natural voiceover or character dialogue: voice discovery, a voice bound to a Character, a script that fits its seconds, style and pace direction, takes, word timings for captions and cuts, and audio QA. Uses the KinoClaw tools."
---

# Generate Voiceover

## 1. Pick the voice
- `search_voices(language?, query?, gender?, category?)` answers with the user's own voices, a large library with native voices per language, and stock voices that speak any language. Filter by language first, then by manner ("warm narrator", "gravelly").
- The voice decides the model: pass `voice_id` and leave `model` out.
- A recurring speaker gets one voice for the whole project: bind it with `update_character(id, voice_id)` and call `generate_speech(text, character_id)` from then on.
- The user's own voice, or a new one from a description: workflow `clone-voice`.

| Need | Model |
| --- | --- |
| Direction in plain words, any language, designed voices | `speech/gemini-tts` |
| Acting with tags inside the line | `speech/elevenlabs` |
| Cheap draft to time the edit | `speech/grok-tts` |
| A clone made from one recording | `speech/minimax` |

## 2. Fit the script to its seconds
- Count the words first. About 2 per second is calm, 2.5 is the ceiling for a natural read: 30 seconds is 65-70 words, 60 seconds is 130-145. Japanese and Chinese: about 7 characters per second.
- Leave half a second of air at both ends of every shot. A line for a 6-second shot has 5 seconds to live in.
- A line that does not fit is cut, not sped up.
- Write for the ear: short sentences, one idea each. Periods and commas only; dashes, brackets and quotes can be read aloud. Spell out numbers, units and abbreviations the way they should sound.
- Up to 5,000 characters per call. Longer scripts: split at paragraph ends and join with `merge_media(operation="merge_audios")`.
- The text is performed exactly as written: no stage directions in it, only the tags of the chosen model.

## 3. Synthesize
`generate_speech(text, voice_id | character_id, extras?)`
- `extras.style` (Gemini): who speaks and how. "A woman in her forties, close to the microphone, unhurried, a slight smile, long pauses between thoughts."
- Tags in the text (ElevenLabs `[whispering]`, Grok `<soft>…</soft>`, Gemini `<short pause>`): right before the words they change.
- `extras.emotion`, `speed`, `pitch` (MiniMax).
- `extras.takes`: 2 for a hook or an emotional line, then let the user choose; 1 for long narration. Every take is charged.
- A setting the model does not have is refused before anything is charged. `get_model_params` lists them.

## 4. Use the timings
Every voice comes with word timings and they stay with the file. The answer shows the length, the pace and each phrase with its start and end.
- Shot lengths and cut points: take them from the phrases, cut in the pauses.
- Captions: `add_subtitles` and `cut_and_reframe_video` use the stored timings, nothing is recognized twice.
- Kinetic type: `{{words:m123}}` inside the HTML of `render_html_video` becomes the word list.
- Every single word in the answer: `extras.word_timestamps=true`. Ask for it only when you will do arithmetic on words.

## 5. Verify by listening
`listen_audio(media, brief?)` on the chosen take: pronunciation of names and numbers, pace, emotional fit. Fix by rewriting the line or the style note, not by regenerating blindly.

## 6. Put it on the picture
- Narration over a finished video: `add_audio_to_video(video_url, audio_url, audio_mode="replace")` (or `audio_mode="mix", track_type="voice", added_volume=1` to keep location sound). Voice tracks play once cleanly from `start_delay_seconds` (default 0) with no fade-in, no fade-out, and no looping.
- Several separate voice lines and SFX at exact timestamps: `render_html_video` with one `<audio data-start>` per line.
- Narration plus music: lay the music with `added_volume` 0.15-0.25 so it never fights the voice.
- Captions from the same script: `add_subtitles(video_url, script=<exact text>)`.
- Clips where every shot speaks in its own voice: `change_voice(video, voice_id)` gives one narrator with the same timing.
- A voiceover alone does not move lips. For a character speaking on camera, the video model speaks the line itself (see `generate-video`, spoken line).

More: `get_workflow(name="generate-voiceover", topic="directing-the-read")` has style notes, tags and settings by model, script surgery with numbers, dialogue, several languages and repairs.
