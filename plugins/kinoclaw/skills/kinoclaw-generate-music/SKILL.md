---
name: kinoclaw-generate-music
description: "Compose songs, jingles, instrumentals and background beds: a brief a musician would understand, lyrics with structure, exclusions, choosing between the two tracks by ear, and fitting the music under a voice and to the length of the video. Uses the KinoClaw tools."
---

# Generate Music

## 1. Decide the role
| Role | Settings |
| --- | --- |
| Bed under a voice | `force_instrumental=true`; few events, no lead melody in the range of the voice |
| Score that carries a scene | `force_instrumental=true`; describe the arc with seconds |
| Song with the user's words | `lyrics` with section tags, `extras.vocal_gender` |
| Song about a topic | `prompt` says the topic, language and style; the words are written for you |

`extras.exclude` and `extras.vocal_gender` work with `lyrics` or `force_instrumental=true`; in a song about a topic say these things in the prompt.

## 2. Write the brief
In English, up to 1,000 characters: genre and sub-genre, tempo in BPM, lead instrument, rhythm section, texture, mood, how it develops, how it ends. "Warm lo-fi hip-hop, 78 BPM, dusty drums with swing, electric piano chords, soft upright bass, no lead melody, steady energy, simple ending." No names of artists, bands or songs: describe what you like about them.

## 3. Generate
`generate_music(prompt, lyrics?, force_instrumental?, title?, label?, extras={exclude, brief})` returns a job; it takes one to three minutes and gives two tracks. `extras.brief` is what the tracks are compared with when they are listened to: write there what the music is for ("bed under a calm female narrator, 40 seconds, must not distract").

The length is not a setting: a track is usually one to three minutes, and you use the part you need.

## 4. Choose by ear
Each track arrives with a description. When you need more, `listen_audio(media, question="Where does the beat enter, where is the peak, is there a clean ending?")`. Let the user pick on `show_board(multi=false)` with the two tracks.
## 5. Put it under the picture
- Finished video with a voice: `add_audio_to_video(audio_mode="mix", original_volume=1.0, added_volume=0.2)`. The track starts from its beginning, fades in and out by itself and stops with the picture. It does not get quieter under the words, so set one level that never covers them: 0.15-0.25.
- Start from the chorus, move the beat onto a cut, or lower the music only under the words: `render_html_video`, see the topic.
- A video without speech: `audio_mode="replace"`, or `mix` when the clip has location sound worth keeping.

Check the mix with `watch_video(question="Is every word clear over the music? Name the seconds where it is not.")`.

More: `get_workflow(name="generate-music", topic="briefs-and-scoring")` has briefs by genre, the lyrics format and cutting to the beat.
