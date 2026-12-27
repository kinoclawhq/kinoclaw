---
name: kinoclaw-layered-design
description: "Turn a flat image, poster, or ad into editable layers: split subject, background, and text into transparent PNGs, re-lay them out without AI redraw, animate them as parallax or kinetic motion, or export a scalable SVG vector. Uses the KinoClaw tools."
---

# Layered Design, Vectors & Maps

Use this when the user wants to move, resize, restyle, or animate parts of a finished picture instead of regenerating it — or needs a vector file.

## Split a flat image into layers
1. **Approve the flat image first.** Generate or import it (`generate_image`, `upload_asset`); splitting a draft wastes credits.
2. **Split:** `split_image_layers(image_url, layer_names?, layer_count?)`. Name the objects you want, one per layer (e.g. `["woman", "headline text", "product", "background"]`); otherwise 3-6 layers are chosen automatically. Add `prompt` to apply an edit and split in one pass.
3. **Each layer is a full-canvas transparent PNG** (`m...`), so layers restack at `x=0, y=0` with no alignment work.
4. **Look at the layers** with `load_image` (four at once): holes, halos, a thing that landed in the wrong layer. Split again with clearer names rather than repair many spots. The layers fit on one `show_board(mode="feedback")` when the user wants to check them.
## Re-lay out without AI redraw
- `compose_image(width, height, layers=[{image_id, x, y, scale, opacity, flip_x}], texts=[...])` restacks layers bottom-to-top and draws crisp text. `x` and `y` are percent of the canvas from the centre, `scale` is around the centre.
- Keep the canvas in the ratio of the original: a layer is stretched to the canvas. For another shape (9:16 story, 16:9 banner) put the same layers into `render_html_image`, where every `<img>` has its own size.
- Replace the headline: hide the text layer and draw new copy with `texts`, or lay out typography in `render_html_image`.

## Animate the layers
- Pass layers to `render_html_video` via `assets` and move them at different speeds for 2.5D parallax, slide the subject in, or animate the headline as kinetic type. See workflow `render-html`.
- For depth-driven parallax or a focus pull on a single photo, get a depth map with `extract_image_map(image_url, kind="depth")`.

## Vectors and maps
- **SVG:** `generate_svg(prompt, image_url?)` returns an editable `.svg` — logos, icons, flat illustrations, or a vector redraw of a reference image. Do not use it for photos.
- **Maps:** `extract_image_map(image_url, kind="segmentation"|"depth"|"normals")` for selective grading masks, parallax, and relighting.
- **Masked edit:** `generate_image(model="nano-banana-3", image_url, prompt, extras={"mask_url": ...})` changes only the white area of the mask.

## Deliver
Name and tag the layer set with `update_asset`, and show the final composite with `show_media`.

More: `get_workflow(name="layered-design", topic="layers-and-motion")` has coordinates with an example, other formats, names for clean layers and motion recipes.
