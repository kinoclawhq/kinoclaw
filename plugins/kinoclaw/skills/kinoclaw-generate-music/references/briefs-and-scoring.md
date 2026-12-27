# Music briefs, lyrics and scoring to picture

## Briefs that work
| Video | Brief |
| --- | --- |
| Product ad, 15-30 s | "Bright modern pop instrumental, 112 BPM, plucky synth, tight claps, round bass, confident, starts at full energy, clear stop at the end" |
| Calm explainer | "Minimal ambient electronica, 90 BPM, soft pulses, warm pads, no drums in front, no lead melody, even energy" |
| Travel or lifestyle | "Indie folk instrumental, 100 BPM, acoustic guitar, light percussion, hopeful, grows after 20 seconds" |
| Drama, trailer | "Cinematic hybrid score, 70 BPM, low strings, slow build, single piano notes, big hit at the peak, then silence" |
| Tech, launch | "Clean electronic, 120 BPM, driving bass, glassy arpeggio, precise, tension then release" |

If it comes back wrong, change the word that led there. "Epic" brings choirs, "corporate" brings ukulele and claps, "lo-fi" brings vinyl noise. Put the unwanted part into `extras.exclude`: "choir, ukulele, vinyl crackle".

## Lyrics
```
[Verse 1]
Morning on the harbour, ropes and salt and light
[Chorus]
Stay a little longer, stay until the night
[Outro]
```
- Section tags in square brackets, one line of text per sung line, 6-10 syllables in a line, about the same in paired lines.
- A 30-second jingle is one short verse and a chorus of four lines at most.
- The user's words go in unchanged. Suggest a change of rhythm, do not make it silently.
- `extras.vocal_gender`: `m` or `f`. Language is the language of the lyrics; name the accent in the prompt if it matters.

## Two ways to work with a cut
1. **Picture first.** The edit exists: note the seconds of the turning points and find a track whose own peak can meet them. Shift the start of the music, not the picture.
2. **Music first.** For a music video or a montage choose the track, ask `listen_audio` for the tempo and the times of the changes, then plan shots in whole bars. One bar of four beats lasts 240 / BPM seconds: 2.0 s at 120 BPM, 2.4 s at 100, 3.0 s at 80. Shots of 4 to 6 seconds become two bars.

## When mixing needs more than one level
In `render_html_video` the track is an `<audio>` element: `data-media-start` skips the intro, `data-start` and `data-duration` place it, `data-volume` sets the level, `data-fade-in` and `data-fade-out` its edges. Two pieces of the same track with different levels (louder before and after the words, quiet under them) give a ducked bed. Take the times of the words from the voice: every speech file keeps its phrases and words. Mixing in detail: `get_workflow(name="render-html", topic="media-use")`.

## Batch and cost
- `estimate_generation(type="music", count=2)`: one generation is always two tracks. Two different briefs side by side teach more than a repeat of one brief.
- Launch music as soon as the length and mood are agreed, with `label="score"`: it renders while the shots do.
- For one film use one track or one family of sound, not a new genre for every scene.

## What usually goes wrong
| Symptom | Fix |
| --- | --- |
| Humming or "ooh" in a bed | `force_instrumental=true` and `exclude: "vocals, choir, humming"` |
| The music is about to start when the video ends | Ask for "starts at full energy, no intro", or start from a later second |
| It stops in the middle of a phrase | Place the ending of the track on the ending of the film, or let the fade do it |
| It fights the narrator | Fewer mid-range instruments: no lead guitar, no solo piano; level 0.15 |
| The track is shorter than the film | It repeats from its beginning: use the second, longer track or a longer brief |
