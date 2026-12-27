---
name: kinoclaw-create-ugc-ad
description: "Creator-style UGC product ad: testimonial, demo, unboxing or product-only with a voice off camera. Presenter and voice first, then the script by shots, approved keyframes, lip-synced clips, captions and quiet music. Uses the KinoClaw tools."
---

# Creator-Style Product Ad

It works when it looks like one person telling one true thing. A phone at arm's length, a real room, short sentences.

The order saves the money: **product and presenter → voice → script by shots → keyframes → clips → cut.** Everything before the clips costs a fraction of one clip, so the user approves the face, the voice, the words and the pictures there. Do not start a clip from text alone unless the user asks for exactly that.

## 1. Brief and format
Product and one benefit, who speaks and to whom, platform (9:16 by default), 15, 20 or 30 seconds, language, what may be claimed. Ask only for what is missing. Photos of the product are needed: a product drawn from a description is another product.

| Format | When | Voice | Read |
| --- | --- | --- | --- |
| Presenter to camera | Testimonial, problem and solution, "my find" | Lips in the picture | This page and topic `talking-shots` |
| Hands and unboxing | The opening, the texture or the way it works sells it | Off camera, or one line to camera | Topic `product-paths` |
| Product only | No presenter, fastest and cheapest | Off camera | Topic `product-paths` |

`get_workflow(name="create-ugc-ad", topic="product-paths")`. Formats mix well: a talking hook, then hands, then the product.

## 2. Product, presenter, place
- **Product:** the photo in the library, a cutout from `remove_background` if the background is busy.
- **Presenter:** `list_characters` first. New one: `create_character(title, description, generate_sheet=true)`. Everyday clothes and an ordinary face are more believable than a model. The user's own face: from their photo, with their consent. Show the sheet and get a yes: every later picture repeats it.
- **Place:** one picture of the empty room by `generate_image`, used in every shot.

## 3. Voice
Choose it before the script is final: the voice sets the pace, and a voice left to chance is new in every clip.

| Way | How | Good for |
| --- | --- | --- |
| Voice of the video model | A model whose `get_model_params` lists `extras.voice`: the same `extras.voice` and `extras.voice_style` in every call | Quick ad, stock voice |
| Recorded line | `search_voices`, or the user's own by workflow `clone-voice` → `update_character(id, voice_id)` → `generate_speech(text, character_id)` per shot → the file in `audio_urls` of the clip | A chosen or own voice, a presenter who comes back in other ads |
| Described in the prompt | The same words about the voice in every prompt | A single clip only |

Let the user hear the first line in the chosen voice before the rest. They do not care which: take one and name it.

## 4. Script by shots
| Shot | Seconds | Words | Example | Picture |
| --- | --- | --- | --- | --- |
| Hook | 4-5 | 7-9 | "I stopped buying coffee on the way to work." | Face close, already talking |
| Problem | 8 | 13-15 | "It was cold before the second meeting, and I paid for it every single day." | Same room, a step back |
| Product in hand | 8 | 13-15 | "I pour it in here at seven. At noon it still burns my tongue." | Label to the camera, one gesture |
| Proof or call | 5-8 | 8-14 | "Fill it once and check it at lunch. The link is below." | Product near the face, eyes on us |

Full sentences, periods and commas only, one thought per shot. Count the words of each line. A claim nobody can prove is removed or softened. Show the table and get a yes: words are free now and cost a clip later.

Then `estimate_generation(items=[...])` with the sheet, the room, every keyframe, the voice, every clip and the music.

## 5. Keyframes: one per shot, before any video
1. The first one: `generate_image(prompt, aspect_ratio="9:16", extras={image_urls: ["c..", "<product>", "<room>"]})`. The prompt is the opening moment of the shot: who, pose, what the hands hold, how close, where the light comes from, "phone photo, no text".
2. Look at it with `load_image`: the face as on the sheet, the label letter by letter, the size of the product in the hand, five fingers, the same room. Get a yes on this one.
3. The others together, each from the **same sheet, product and room**, not from the previous keyframe: copies of copies drift. Change the distance and the angle a little from shot to shot, keep clothes, light and the side of the window.
4. Show them all in the order of the script. `show_board` with one tile per shot; redo only the marked ones. A wrong hand or letter: `edit_image_region`, not a new picture.

## 6. Pilot, then the rest
Model: `list_models(category="video")`, 9:16, the needed `durations`, speech in its guide. For recorded lines it must have `audio_input`.

1. The hardest shot first, usually "product in hand":
   - voice of the model: `generate_video(prompt, model, image_url="<keyframe>", duration=8, aspect_ratio="9:16", audio=true, label="shot 3")`, the line in quotes with its language;
   - recorded line: `generate_video(prompt, model, image_urls=["<keyframe>", "c..", "<product>"], audio_urls=["<line>"], duration=8, aspect_ratio="9:16", audio=true, label="shot 3")`. Most models take a recording together with references and not with a start frame (`not_with_frames`), so the keyframe goes first among the references. Name the recording in the prompt as `name_in_prompt` says. The clip is about a second longer than the line.
2. Prompt: what moves from the keyframe on, one action, what the hands do with the product, camera ("handheld selfie, chest up, eye level"), the line, "no music, no on-screen text".
3. `watch_video(media, expected_speech="<line>", question="Are the lips in time? Is the label of the product readable and right? How many fingers?")`.
4. Approved: the other shots back to back, the same model and the same voice, each from its keyframe.

## 7. Cut
1. Trim the silence around each line (`trim_video`), leave a quarter of a second.
2. Hide the joins: a cutaway of the product for 1.5-2 seconds, or a slightly closer frame on the next shot. Joining: `merge_media(operation="merge_videos")`.
3. Music last but one: `add_audio_to_video(audio_mode="mix", added_volume=0.15)`. Then `add_subtitles(video_url, script=<exact text>)`.
4. `watch_video(transitions=true, expected_speech=<script>)`: the first three seconds, the product in view, every word clear, the captions off the face and the label, the call understood. Fix what is found, `show_media`.

There is also a ready edit for a talking reel: `apply_video_template(action="list")`, then `guide` for what it needs, then `build`.

More: `get_workflow(name="create-ugc-ad", topic="talking-shots")` has prompts, recorded lines, keeping the voice the same, product in hands, cutaways and repairs. For several versions: `ad-variations`. Longer than a minute: `build-film`.
