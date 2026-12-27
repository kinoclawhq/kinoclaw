# Directing a read

## The order of work
1. Script with the words counted. 2. Voice. 3. One test phrase, the hardest one: a name, a number, the emotional line. 4. `listen_audio` on it. 5. The full script with the same settings. 6. Picture cut to the phrases.

The test costs a few characters and saves a second full recording. For a series write down the voice, the style note and the settings once and repeat them word for word.

## What each model listens to
| Model | How to direct it | Do not |
| --- | --- | --- |
| `speech/gemini-tts` | `extras.style`: a sentence or two about the person, the place and the pace. In the text: `<short pause>`, `<long pause>`, `<breath>`, `<sigh>`, `<laugh>`, `<whispers>` | Ask for an exact speed. Put the style inside the text: it would be read |
| `speech/elevenlabs` | Tags before the words they change: `[whispering]`, `[excited]`, `[slowly]`, `[sighs]`, `[laughs]`. `extras.stability`: 0.3 for acting, 0.7 for an even narrator | Stack tags: one per change of mood |
| `speech/grok-tts` | `[pause]`, `[long-pause]`, `[laugh]`, `<slow>...</slow>`, `<soft>...</soft>`, `<whisper>...</whisper>`; `extras.speed` 0.7-1.5 | Expect theatre |
| `speech/minimax` | `extras.emotion`, `speed` 0.5-2, `pitch` -12 to 12, `language_boost`; pauses as `<#0.5#>` seconds; `(laughs)`, `(sighs)` | Large pitch shifts: the voice stops being the person |

The voice decides the model. The current list of settings is in `get_model_params`; a setting the model does not have is refused before the charge.

## Style notes
Say who, to whom, where and how fast:
- Explainer: "A patient teacher in her thirties talks to one person across the table. Even pace, clear endings, a small smile."
- Ad: "A friend who has just found something good. Quick, close to the microphone, the last word firm."
- Documentary: "A man in his fifties, low and dry, no pathos. Long pauses after facts."
- Bedtime story: "Very quiet, slow, almost a whisper, every sentence falls at the end."

"Professional, engaging, high quality" gives nothing to act.

## Script surgery
A 6-second shot: 5 seconds of speech, 10-12 words.
- Before, 21 words: "Our innovative new bottle has been carefully designed in order to keep your favourite drinks cold for a full twenty-four hours."
- After, 11 words: "Fill it in the morning. It is still cold at night."

Write for the ear: "twenty twenty-six" for 2026, "three point five" for 3.5, "A P I" for API, "doctor Lee" for Dr. Lee. Unknown names: spell them the way they sound and test them. Keep the original spelling for captions: pass it in `script` of `add_subtitles`.

## Dialogue
One call per line, one `voice_id` per character, bound to the Character. Start the lines together with `wait=false` and labels "Mira 1", "Tom 1". Join with `merge_media(operation="merge_audios")` when they follow each other without gaps, or place them by `data-start` in `render_html_video` when the pauses matter: 0.2-0.4 s between quick replies, 0.8 s and more after a line that hurts.

## Several languages
Translate for length, not only for sense: the shot does not grow. The same person in several languages: a library voice of that language, or a designed or Google-cloned voice with the same `extras.style`. Check every version with someone who speaks it, or at least with `listen_audio` and the question "Which words are pronounced wrong?"

## Repairs
| Heard | Fix |
| --- | --- |
| A name is wrong | Respell the name, record that phrase only |
| Too fast | Cut words. Then "unhurried" in the style, or `<short pause>` |
| Flat | One concrete action in the style: "she is holding back a laugh" |
| A different tone in the second half | Split at a paragraph, same style note on both parts |
| An audible join | Join in a pause between sentences, never inside one |
| Reads the tags aloud | The tag belongs to another model |

## Plan and approval
`estimate_generation(type="speech", text=..., voice_id=..., extras={"takes": 2})` gives the credits and the seconds. Two takes are possible for scripts of up to a minute. Put the takes on `show_board(multi=false)`, labelled by what differs: "calm", "brighter".