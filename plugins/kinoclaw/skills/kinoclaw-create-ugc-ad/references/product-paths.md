# Ads without a talking face: product only, hands, unboxing

The voice is off camera, so no lips to match. The line decides the seconds, the picture shows what the line says.

## The common order
1. Voice: `search_voices`, then the whole script in one `generate_speech` call. One take sounds like one person. The answer has every phrase with its start and end.
2. Shots from the phrases: each one lasts from the start of its phrase to the start of the next. Cuts go into the pauses.
3. Keyframes from the real product photo, one per shot, all approved together.
4. Clips from the keyframes with `audio=false` where the model allows it. Prompt: "nobody speaks, no music".
5. Join the clips, put the voice on with `add_audio_to_video(audio_mode="replace")`, then music under it with `audio_mode="mix"`, captions last.

## Product only: 15 seconds
| Shot | Seconds | Picture | Line |
| --- | --- | --- | --- |
| Hook | 3 | The strangest true thing it does, very close | "Hot at seven in the morning." |
| Use | 5 | It stands where people keep it, one thing happens | "Eight hours on my desk, and nobody touched it." |
| Proof | 4 | The detail that explains why | "Two steel walls with nothing between them." |
| End | 3 | Whole product, still, free space for the words | "Look for it below." |

- The product stands still and the camera moves in slowly, straight ahead. A camera that flies around the product bends its shape and invents the back.
- Name the parts in the prompt and close with them: "the same cap, label and handle from the first frame to the last".
- One change per shot: steam, a drop, light moving over the metal. Two changes melt.
- A shot of a still product does not need a video model: the photo with a slow push-in by `stitch_clips` or `render_html_video` keeps every letter.
- Price, badge and call to action are added in the edit, never in the prompt.

## Hands and unboxing
Ask how it really opens before anything is drawn: a photo of the closed box, the open box and the lock or lid. What the model has not seen it invents.

| Shot | Start of the shot | One action | End of the shot |
| --- | --- | --- | --- |
| Box | Closed box on the table, hands at its sides | Hands turn it to the camera | The front is readable |
| Opening | The right hand holds the edge of the lid | The lid goes up | Lid open, the product still inside |
| Taking out | Fingers around the product | Hands lift it above the box | Product in the air, box below |
| First use | Product on the table | One press, pour or click | The result is visible |

- Write contact and result, not mood: "the right hand holds the tab and pulls the lid up, it stops open, the product stays in its place". Words like "elegant" or "satisfying" do not tell the hands anything.
- Keyframes of the start and of the end, both approved, hold a difficult action best: `image_url` and `last_frame_url` on a model that takes both.
- The same hands in every shot: sleeves, nails, a ring. Describe them once and repeat the words.
- What does not work in two takes is cut away: the hand reaches for the lid, cut, the box is open. Viewers read it as one movement.
- Sound sells an unboxing: paper, a click, a lid. `list_sound_effects` first, then `generate_sound_effect`, each on its moment.
- One line to camera at the start or the end: shoot it as in topic `talking-shots`, with the same clothes as the hands.

## Check
`watch_video(media, question="Is the product the same object in every shot: shape, label, colour, number of parts? How many fingers? Does anything open or move by itself?")`. Compare one frame of every clip with the source photo by `load_image`.

The box shows only what the buyer gets: no extra parts, no size that is not true, no result the product does not give.
