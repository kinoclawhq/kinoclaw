# HyperFrames Motion Composition Reference

## Root structure & canvas sizes
- Every composition must have a root element with `data-composition-id` and explicit duration/fps attributes.
- Standard formats supported by `render_html_video`:
  - `16:9` -> `1280x720`
  - `9:16` -> `720x1280`
  - `1:1` -> `720x720`
  - `4:5` -> `720x900`
- Frame rate: 30 fps, max duration 90 seconds. Maximum HTML size: 120,000 characters.

## Asset binding
- Pass library assets via `assets`: `{"assets/hero.mp4": "m12", "assets/brand.png": "m15", "assets/pop.mp3": "sfx:pop"}`.
- In `method="generate"` or `method="edit"`, you can also pass `asset_ids: ["m12", "m15"]` (auto-bound under `assets/...`) and `theme_id` from `list_themes` so brand colors, typography, and assets are injected automatically.
- Reference bound files as relative paths (`assets/hero.mp4`, `assets/brand.png`) in HTML.
- External network access during render is restricted except `cdn.jsdelivr.net` for GSAP and shader utilities.
- Reliable multilingual fonts available in render environment: Inter, Montserrat, Oswald, Roboto, Open Sans, Playfair Display, EB Garamond, JetBrains Mono, IBM Plex Mono, Noto CJK.

## Studio blocks & motion polish
- Search reusable blocks with `list_motion_blocks` and inspect with `get_motion_block` before hand-coding complex choreography (kinetic titles, camera push-ins, split-screens, caption tracks).
- Pass referenced block files in `blocks: ["block-name"]`.
- Avoid CSS `filter` directly on `<video>` elements; keep video playback hardware-clean and use subtle grading layers or overlays.
- For transparent motion overlays (lower thirds, callouts, badges) to composite over footage, set `transparent=true` (outputs WebM with alpha).

## Iterative editing workflows
1. **Manual line-patch (cheapest, no LLM cost):** Render with `render_html_video(html=..., format=...)`, inspect with `watch_video`, fetch exact line numbers with `get_html_video_source(media="m...", find=...)`, and patch via `render_html_video(base="m...", ops=[...])` or `edits=[...]`.
2. **Prompt-made & prompt-edited:** Call `render_html_video(method="generate", prompt=..., duration=..., format=..., model=...)` to author, lint, render, and visually self-check in one background job (`check_job`), then refine either with `render_html_video(method="edit", media="m...", instruction=...)` or manual `base` + `ops`/`edits`.
