# Working with layers: coordinates, formats, motion

## How compose_image places things
- A layer is drawn over the whole canvas at `scale: 1`. `scale` enlarges or shrinks it around the centre.
- `x` and `y` are a shift from the centre in **percent of the canvas**: `x: 25` moves a layer right by a quarter of the width. `0, 0` puts it back in its place.
- A layer is stretched to the proportions of the canvas. Keep the canvas in the ratio of the original picture. For another ratio see "Another format".
- Up to 12 layers from bottom to top and up to 20 texts.
- A text: `{"text": "Summer sale", "x": 8, "y": 10, "size": 96, "font": "montserrat", "bold": true, "color": "#1A1A1A", "align": "left", "max_width": 60, "stroke_width": 0}`. `x`, `y` and `max_width` are percent of the canvas from the upper left corner, `size` is pixels.

Example, the subject larger and to the right, a new headline on the left:
```json
{"width": 1600, "height": 1000,
 "layers": [{"image_id": "m31"}, {"image_id": "m32", "x": 18, "scale": 1.1}],
 "texts": [{"text": "Made to last", "x": 6, "y": 38, "size": 110, "max_width": 45, "color": "#FFFFFF"}]}
```

## Another format
From 1:1 to 9:16 use `render_html_image`: each layer is an `<img>` with its own size and place, nothing is stretched. Pass the links of the layers in `inline_images=[{"token": "HERO", "url": "<link>"}]` and write `<img src="{{HERO}}">`; `show_media` gives the links. The background layer rarely covers a new shape: extend it with `generate_image(image_url=<background>, aspect_ratio="9:16", prompt="Extend the same background, no objects, no text")`.

## Getting clean layers
| Picture | Ask for |
| --- | --- |
| Person on a scene | "woman with her hair and bag", "background without people" |
| Poster | one name per block of text, "illustration", "paper texture" |
| Product ad | "bottle with its shadow", "splash", "background" |

Name three to six things that together make the whole picture. Look at every layer with `load_image`: holes behind the subject, a doubled object, a halo of the old background. A small hole is repaired by `edit_image_region`; a bad split is repeated with better names, not patched for an hour.

## Motion recipes for render_html_video
| Effect | Layers | Movement |
| --- | --- | --- |
| Parallax | background, middle, subject | Background 2%, middle 5%, subject 9% of the width over 5-6 s, one direction, slow start and end |
| Reveal of a poster | background, illustration, headline | Background fades in 0.4 s, illustration rises 0.6 s, words of the headline follow each other by 0.08 s, a second of rest at the end |
| Product drop | background, shadow, product | Product falls 0.5 s with a small settle, the shadow grows with it, a hit sound at contact |
| Depth push-in | photo, depth map | The map drives how far each area moves; keep the push under 6% or the edges tear |

Enlarge the background layer by 10-15% so that its edges never appear. Code, easing and the checks of the renderer: `get_workflow(name="render-html", topic="hyperframes")`.

## Vectors
`generate_svg` is right for shapes that must stay sharp at any size: logo ideas, icons, flat illustrations. Say the number of colours, "flat shapes, no gradients, no text". A final logo needs a designer's hand and a check that it does not resemble another brand. A photo as SVG is large and rough: do not offer it.

## Order that saves credits
Flat picture approved → one split → layouts in `compose_image` or HTML → motion. A new idea for the picture after the split means a new split. `estimate_generation` does not price the split and the maps: say that they are charged when they run.
