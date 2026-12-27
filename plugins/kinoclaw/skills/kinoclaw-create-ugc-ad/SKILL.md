---
name: kinoclaw-create-ugc-ad
description: "Creator-style product ad with a presenter who talks to the camera: script in short beats, one presenter and one product in every shot, lip-synced lines, cutaways, captions and quiet music. Uses the KinoClaw tools."
---

# Creator-Style Product Ad

It works when it looks like one person telling one true thing. A phone at arm's length, a real room, short sentences.

## 1. Brief
Product and one benefit, who speaks and to whom, platform (9:16 by default), 15, 20 or 30 seconds, language, what may be claimed. Photos of the product are needed: a product drawn from a description is another product.

## 2. Presenter and product
- Presenter: `list_characters`, or `create_character(title, description, generate_sheet=true)`. Everyday clothes and an ordinary face are more believable than a model. The user's own face: from their photo, with their consent.
- Product: the photo in the library, a cutout from `remove_background` if the background is busy.
- Place: one picture of the room by `generate_image`, used in every shot.

## 3. Script in beats
| Beat | Seconds | Words | Example |
| --- | --- | --- | --- |
| Hook | 4-5 | 7-9 | "I stopped buying coffee on the way to work." |
| Problem | 8 | 13-15 | "It was cold before the second meeting, and I paid for it every single day." |
| Product in hand | 8 | 13-15 | "I pour it in here at seven. At noon it still burns my tongue." |
| Proof or call | 5-8 | 8-14 | "Fill it once and check it at lunch. The link is below." |

Full sentences, periods and commas only, one thought per beat. Count the words of each line. Show the script and get a yes: words are free now and cost a shot later.

## 4. Choose the model and estimate
You need speech in the clip and at least two references (presenter, product). In `list_models(category="video")`: `supports_audio`, `max_refs` of 2 or more, 9:16, the needed `durations`; the guide of the model says how well it speaks. `estimate_generation(items=[...])` with the sheet, the room, every beat and the music.

## 5. Pilot, then the rest
1. The hardest beat first, usually "product in hand": `generate_video(prompt, model, image_urls=["c..", "<product>", "<room>"], duration=8, aspect_ratio="9:16", audio=true, label="beat 3")`.
2. Prompt: who (as on the sheet), where, what the hands do with the product, camera ("handheld selfie, chest up, eye level"), the voice, the line in quotes with its language, "no music, no on-screen text".
3. `watch_video(media, expected_speech="<line>", question="Are the lips in time? Is the label of the product readable and right? How many fingers?")`.
4. Approved: the other beats back to back with the same model, references and description of the voice.

## 6. Cut
1. Trim the silence around each line (`trim_video`), leave a quarter of a second.
2. Hide the joins: a cutaway of the product for 1.5-2 seconds, or a slightly closer frame on the next beat. Joining: `merge_media(operation="merge_videos")`.
3. Music last but one: `add_audio_to_video(audio_mode="mix", added_volume=0.15)`. Then `add_subtitles(video_url, script=<exact text>)`.
4. `watch_video(transitions=true, expected_speech=<script>)`, fix what is found, `show_media`.

There is also a ready edit for a talking reel: `apply_video_template(action="list")`, then `guide` for what it needs, then `build`.

More: `get_workflow(name="create-ugc-ad", topic="talking-shots")` has prompts, keeping the voice the same, product in hands, cutaways and repairs. For several versions: `ad-variations`.
