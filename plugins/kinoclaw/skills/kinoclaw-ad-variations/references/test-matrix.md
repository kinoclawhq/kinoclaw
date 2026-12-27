# What to vary and how to do it cheaply

## Axes
| Change | Keep | Tools | Cost |
| --- | --- | --- | --- |
| Hook | Body, voice, offer | `generate_video` or `render_html_video`, `merge_media` | One short clip per version |
| Opening text only | Everything filmed | `render_html_video` over the first seconds | A render |
| Voice | Script, picture | `generate_speech` with another `voice_id`, `add_audio_to_video` | Speech and a render |
| Narrator over clips with speech | Words, timing | `change_voice` | By the minute |
| Offer or call to action | All but the last seconds | `trim_video`, a new end card in `render_html_video` | A render |
| Order of moments | All material | `cut_and_reframe_video(segments=[...])` | A render |
| Language | Picture | translation, `generate_speech`, `add_subtitles` | Speech and a render |
| Format 9:16, 1:1, 4:5, 16:9 | Content | `cut_and_reframe_video` or `scale_video` | A render |

Start with the cheap axes. Generated video is worth it when the hook needs a picture nobody filmed.

## A matrix for one week
Hooks A, B, C on the same body and the original as a control: four files, one question. When a winner is known, the next round changes the offer on the winning hook. Three hooks times three offers times two voices are eighteen files and no answer.

## Repeating versions: a template
More than four versions of a still card with a text or a price: `create_template(kind="html", html="... {{headline}} ... {{price}} ...", parameters=[...])`, then `render_template(template_id, renders=[{...}, {...}])`, up to 10 sets of values per call. The layout is approved once.

## Languages
- Translate the idea of the hook, not the words. The line must fit the same seconds: count again.
- Captions and end cards are part of the translation. Text inside the filmed picture stays foreign: choose shots without it.
- A person who speaks on camera needs a new shot in that language; a voice laid over moving lips looks dubbed. Cut to the product while the voice speaks.
- Let a native speaker read the lines before they run.

## Formats
- 9:16 from 16:9: `cut_and_reframe_video` with `framing="crop"` and `focus_x` per range; `pad` for screens and tables.
- Text near the edges: keep the lower fifth and the upper tenth of a vertical video free for the interface of the platform.
- Captions are burned in after reframing, not before.

## Joins that do not show
| Problem | Fix |
| --- | --- |
| Loudness jumps at the join | Set the level of the hook's voice with `added_volume`; music under the whole film goes on last, after the join |
| Music of the master starts in the middle | Move the seam to a pause, or take the body without music if the user has it |
| Two colour worlds | Name the light and palette of the body in the prompt of the hook |
| The same person looks different | Hooks without a face, or the person as a Character from a frame of the master |
| A black frame | Shorten one side by 0.1 s with `trim_video` |

## Honest ads
No invented reviews, numbers, "before and after" or doctors. An invented presenter is a presenter and not "a customer". If the user asks for a claim you cannot source, ask what supports it and write the hook around a fact.
