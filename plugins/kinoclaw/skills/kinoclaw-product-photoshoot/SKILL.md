---
name: kinoclaw-product-photoshoot
description: "Turn one product photo into a consistent set: clean cutout, studio hero, details, scale, lifestyle scenes, ad and marketplace crops, with the shape, label and colour of the real product kept. Uses the KinoClaw tools."
---

# Product Photoshoot

The product is real, everything around it may be invented. The buyer must receive what the picture shows, so the shape, the label, the colour and the number of parts never change.

## 1. Get good source photos
One sharp front photo is the minimum. Ask for the back, a side and the label close up when those will be shown: the model invents what it has not seen. Bring files in as described in the main workflow, look with `load_image`: focus, glare on the label, cut edges, true colour.

Cluttered background: `remove_background(media_url, type="image")` gives a transparent cutout. Look at its edges, handles and glass.

## 2. Plan the set
Agree on the list before generating. Six pictures cover most shops:

| Shot | Shows | Ratio |
| --- | --- | --- |
| Hero | Whole product, clean background | 1:1 or 4:5 |
| Three-quarter | Depth and material | 4:5 |
| Detail | Texture, label, mechanism | 1:1 |
| Scale | In a hand or next to a known object | 4:5 |
| In use | A person or a place, one clear story | 4:5 or 9:16 |
| Wide | Free space for a headline | 16:9 |

Write one look for the whole set and paste it unchanged into every prompt: surface, light direction, palette, lens. "Matte warm-grey stone, soft window light from the left, long soft shadow to the right, beige and olive, 85 mm, shallow depth."

## 3. One pilot, then the set
1. `estimate_generation(items=[...])` for the pilot and the set; show the total.
2. Make the hero first: `generate_image(prompt, image_url=<product photo>, model, aspect_ratio)`. More sources go in `extras.image_urls`. When the look is worth a choice: `compare_models` on 2-4 models.
3. Compare with the original: `load_image(image_urls=[<source>, <hero>])`. Read the label letter by letter, count parts, compare proportions and colour.
4. After the user's yes start the rest back to back, each with a `label` ("detail", "scale"), from the **source photo**, not from the hero: copies of copies drift.

Prompt pattern: what stays ("the bottle exactly as in the image: same shape, cap, label text and colour"), then where it stands, light, camera, what is not there ("no extra objects, no added text").

## 4. Fix the spot, not the picture
A bent letter, a sixth finger, a wrong cap: `edit_image_region(image_id, edits=[{part, prompt}], reference_image_ids=[<source>])`, up to 6 spots per call. A label that keeps breaking: put the real cutout over the generated scene, see the topic.

## 5. Approve and finish
Put the set on `show_board`, each tile labelled by its shot. Finish only the ticked pictures and fix what was marked.
`crop_image(aspect_ratio, focus)` for other formats, `upscale_image(extras={"image_size": "4K"})` for the final picks only, `update_asset` for names and one campaign tag. Prices, badges and headlines are added with `render_html_image` or `compose_image`, never generated.

More: `get_workflow(name="product-photoshoot", topic="shots-and-materials")` has light by material, prompts for each shot, exact labels and marketplace rules.
