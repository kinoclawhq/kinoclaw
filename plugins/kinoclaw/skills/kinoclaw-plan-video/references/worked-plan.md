# A plan from brief to numbers

## Which production fits
| The user says | Production | Next workflow |
| --- | --- | --- |
| "Explain our service" | Motion graphics with a voice | `render-html` |
| "Show my product" | Product shots, a voice or only music | `product-photoshoot`, then `generate-video` |
| "Like a blogger would" | A presenter who talks | `create-ugc-ad` |
| "A story about my character" | Narrated film | `build-film` |
| "Clips from my podcast" | Cutting | `create-reels` |
| "Many versions of this ad" | Variations | `ad-variations` |

Mixed productions are normal: filmed shots for feeling, HTML for facts, numbers and prices.

## Example: 30 seconds for a steel cup, 9:16
Brief: people who drive to work; one benefit, still hot at noon; the user has two product photos and a logo; English, narrated.

| # | s | Picture | Source | Voice | Words |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 | Hand pours coffee, steam, dark kitchen | Clip from a keyframe with the product photo | "Seven in the morning." | 4 |
| 2 | 6 | The cup on the seat of a car, city passes by | Clip from a keyframe | "The drive, two calls and one long meeting." | 8 |
| 3 | 6 | Clock turns from 7 to 12 | HTML | "Five hours later most coffee is a memory." | 8 |
| 4 | 6 | Lid opens, steam rises | Clip from a keyframe | "This one still burns your tongue." | 6 |
| 5 | 8 | Product, logo, one line of text | HTML with the real photo | "One cup. Hot at noon. Take it with you tomorrow." | 10 |

36 words for 30 seconds: calm, with air. The text on screen in shot 5 comes from HTML, so it is always spelled right.

```json
{"items": [
  {"label": "keyframes", "type": "image", "model": "<image model>", "count": 3},
  {"label": "clips", "type": "video", "model": "<video model>", "duration": 6, "resolution": "720p", "aspect_ratio": "9:16", "count": 3},
  {"label": "voice", "type": "speech", "voice_id": "<voice>", "text": "Seven in the morning. ..."},
  {"label": "music", "type": "music"}]}
```
Run it for the draft and the final model. The HTML cards, the assembly and the checks are charged when they run and are small next to the clips.

## Order of work
1. Voice first: its phrases fix the seconds of every shot. 2. Keyframes together, approval. 3. One pilot clip. 4. The other clips, music and HTML at the same time. 5. Assembly, captions, check. Mark in the plan what waits for what: only the pilot and the approvals stop the line.

## Points where the user decides
| Point | Show | Why here |
| --- | --- | --- |
| Shot list and tier | The table and the totals | Free to change |
| Character or product look | One picture | It is in every shot |
| Keyframes | All of them together, on `show_board` | The last cheap moment |
| Pilot clip | One clip | Motion and style |
| Final cut | The film | Marks on single places |

Two or three stops for a short piece are enough. If the user said "just do it", keep the first one as a short message and go on.

## Check of the plan before it is shown
- Every line fits its shot: words against seconds minus one.
- Every fact on screen and in the voice comes from the user.
- No text inside AI pictures.
- Every person and product has a source file or a Character.
- The model really has the length, ratio and references of the plan: the estimate refuses it otherwise.
- The first two seconds work without sound.
- The last shot says what to do next.

## When it does not fit the credits
In this order: fewer generated shots and more HTML or user footage; shorter clips; a lighter model; 480p for the draft pass. Not in this list: dropping the voice, the pilot or the check. A re-shoot costs more than any of them.
