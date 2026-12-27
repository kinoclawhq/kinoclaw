---
name: kinoclaw-generate-image
description: "Generate new still images or edit existing photos with KinoClaw: model selection, prompting, text accuracy, localized region edits, masked edits, cutouts, layers, SVG vectors, upscaling, and model comparisons."
---

# Generate & Edit Images

## Steps
1. **Check existing assets:** Call `search_assets(type="image")` if the user refers to an earlier image. Import external public URLs with `upload_asset(type="image")`.
2. **Select model:** Call `list_models(category="image")` and `get_model_params(model=...)` to check supported aspect ratios, max counts, transparent background support, and `credits_per_image`. Iterate on a low-credit 1K model, then step up resolution on the approved image.
3. **Write a concrete prompt:** Specify subject, composition, framing, lighting, color palette, surface materials, and style. Put exact on-image text inside double quotes.
4. **Choose the right tool:**
   - New image or whole-frame edit: `generate_image(prompt, model?, image_url?, aspect_ratio?, num_images?, remove_background?)`.
   - Fix one spot (text, logo, object) while keeping every other pixel intact: `edit_image_region(image_id, part, prompt)` (supports batch `edits` up to 6 regions).
   - Compare 2-4 models side by side: `compare_models(prompt, models=[...])` (see "One prompt on several models"). It answers with a board: the user ticks the picture they like.   - Stack layers and crisp text without AI redraw: `compose_image`.
   - Transparent PNG cutout: `remove_background(media_url, type="image")`.
   - Higher resolution (2K/4K/8K): `upscale_image(image_url, extras={"image_size": "4K"})`.
   - Split a finished image into editable transparent layers: `split_image_layers(image_url, layer_names?)` (workflow `layered-design`).
   - Scalable vector logo, icon, or flat illustration: `generate_svg(prompt, image_url?)`.
   - Change only a painted area: `generate_image(model="nano-banana-3", image_url, prompt, extras={"mask_url": ...})` (white = change).
5. **Poll & organize:** Several images: start them back to back with a `label` each, then collect them with one `check_job(job_ids=[...], wait_seconds=45)`. A single image: `wait=true` returns the file in the same call when it is ready within 45 seconds. Name and tag keeper assets with `update_asset`.
6. **Look, then show:** `load_image(image_url="m...")` is free and lets you see the result: check it against the brief, read every word of on-image text, look at hands and faces. Then present it with `show_media` and say what you would still change. Never describe an image you have not looked at. Several candidates for one slot go on a board: `show_board(title, items=[{label, asset_id}, ...])`, then continue from the user's pick and fix what they marked with `edit_image_region`.
## One prompt on several models: when and how
- **When:** a hero visual (poster, cover, key ad), exact on-image text, or a likeness where models differ a lot. Also before a long series: choose once, then keep the model.
- **When not:** drafts, simple edits, or a model the user has already named.
- **How:** choose 2-4 IDs that support the same aspect ratio, and editing if `image_url` is passed. Show the total from `estimate_generation(items=[...])` and wait for the user's yes. Then `compare_models(prompt, models, aspect_ratio, image_url?)`. If one model cannot take the settings, nothing starts and the answer names it.
- **After:** look at every result with `load_image`, show them together with one line on each and its credits, let the user pick. For video use parallel `generate_video` calls (`generate-video`, section 7).

## When an image fails
- `moderation: ...`: the provider refused the content, the credits are back, nothing is repeated. Read the reason and rewrite the prompt or replace the reference; the same call will be refused again.
- A refusal that names a parameter (`aspect_ratio: ...`, `num_images: ...`): pass one of the values it lists. Nothing was charged.
- Temporary faults are repeated for you on the same model, up to three attempts. "attempt 2 of 3" or "second route" in `check_job` means keep waiting; the credits do not change.
- Failed after all attempts: tell the user what the error says. Another model only if the user chooses it.
