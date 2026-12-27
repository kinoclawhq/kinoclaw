# Shots, materials and exact labels

## Light by material
| Material | Light | Watch for |
| --- | --- | --- |
| Glass, liquid | From behind or the side, dark edges of the outline, a bright background | Bubbles, a level of liquid that changes between shots |
| Polished metal | Large soft source, black and white cards reflected | Reflections of a room that is not there |
| Matte plastic, cardboard | Soft side light | A flat look: ask for a visible shadow |
| Fabric, knit | Low side light that shows the thread | Pattern that melts: take the detail shot from a real close-up |
| Cosmetics, cream | Bright, high key, small wet highlights | Extra text on the jar |
| Food | Back light, warm, slight steam | Portions bigger than in reality |
| Jewellery | Small hard highlights on a soft base | The number of stones and prongs |

## Prompts by shot
- **Hero:** "The jar exactly as in the image, same lid, label and colour, centred on a matte limestone block. Soft light from the upper left, one long shadow. Plain warm-white background, 85 mm, everything sharp. No other objects, no added text."
- **Detail:** "Close-up of the lid and the upper third of the label of this jar, raking light, the texture of the lid visible, label text unchanged."
- **Scale:** "A woman's hand holds the jar at chest height, natural grip, five fingers, the jar is as tall as her palm." Give the real size in words the model can draw.
- **In use:** one person, one action, the product in focus and not covered.
- **Wide with space:** "The jar in the right third, empty even background on the left two thirds."

## When the label must be exact
Small text and logos bend in any generator. In this order:
1. Another try with the label text quoted and a close source photo in `extras.image_urls`.
2. `edit_image_region` on the label with the source as a reference.
3. The real pixels: generate the empty scene with the right light and a place for the product, take the cutout from `remove_background`, and put it on top in `render_html_image` (an `<img>` with the link of the cutout, a soft CSS shadow under it). The angle of the product then has to match the source photo.

## Choosing a model
Read `list_models(category="image")`: `supports_edit`, `max_references`, `transparent_background`, `credits_per_image`. Work at 1K, raise only the approved picture. For a set stay on one model from the first shot to the last. A model that takes four references cannot hold product, hand, room and style at once: name the two that matter.

## Rules that save a listing
- Marketplaces usually want the main photo on plain white, without text or props, the product filling most of the frame. The rules differ and change: ask the user for the rule of the shop.
- Nothing that is not in the box. A prop that could be taken for a part goes out.
- Colour: compare with the source side by side. "Olive" in the title and brown in the photo is a return.
- Before and after pictures, medical effects, certificates: only what the user can prove.

## Batch check before delivery
`load_image` with four at once: same light direction, same white, same size of the product in the frame, label right in every picture. One picture out of the row is remade, not the set. Lost ids and running jobs: `get_workflow(name="kinoclaw", topic="jobs-and-recovery")`.
