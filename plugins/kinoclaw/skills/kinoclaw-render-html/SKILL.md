---
name: kinoclaw-render-html
description: "Render deterministic HTML/CSS still graphics (PNG) or HyperFrames + GSAP motion videos (MP4/WebM) — either by authoring HTML directly with 400+ studio blocks or via prompt-made generate/edit modes. Uses the KinoClaw tools."
---

# Deterministic HTML Image & Motion Video

Use HTML rendering when the user wants crisp typography, brand layouts, UI explainers, kinetic titles, data charts, or transparent overlays.

## Still graphic -> PNG (`render_html_image`)
1. Write a self-contained HTML/CSS document with exact fixed `width` and `height`, `margin: 0`, `overflow: hidden`, and explicit fonts.
2. Pass public image URLs via `inline_images: [{token, url}]` and reference `{{token}}` in HTML.
3. Call `render_html_image(html, width, height, transparent?, name?)`.

## Choosing a motion video mode (`render_html_video`)
Pick the mode that fits the job and budget:
- **Write HTML yourself (`html` / `base` + `ops`/`edits`) or `apply_video_template`** — lowest cost (render only) and exact pixel control. Prefer this for simple title cards, lower-thirds, overlays, template builds, or small targeted copy/color/timing tweaks.
- **Prompt-made motion (`method="generate"`)** — KinoClaw authors the HyperFrames HTML with your chosen model, fixes lint issues, renders, visually checks a contact sheet, and applies one polish pass before delivering. Best for multi-scene promos, UI explainers, or when you want a self-checked result in one job.
- **Plain-language edit (`method="edit"`)** — patches the saved HTML of a prior `render_html_video` asset (`media="m..."`) via `ops`/`edits` from a natural-language `instruction`, then re-lints, renders, and visually checks it.

## Mode A: Author HTML yourself (cheapest & most exact)
1. **Browse studio blocks first:** Call `list_motion_blocks(query=...)` and `get_motion_block(name=...)` to reuse tested cameras, kinetic typography, transitions, and UI scenes instead of writing animations from scratch.
2. **Load deep reference when authoring complex HTML:** Call `get_workflow(name="render-html", topic="hyperframes-guide")` for canvas sizes, asset binding, and the patch workflow. The full official HyperFrames authoring skill (same version as the renderer) is available as topics: `topic="hyperframes"` (composition rules, timing, GSAP, captions, lint), `topic="media-use"` (video/audio treatments and mixing), and `topic="hyperframes-index"` for the list of every reference file; read one section with `topic="<path>#<heading>"`.
3. **Render:** Call `render_html_video(html, format="16:9"|"9:16"|"1:1"|"4:5", assets={...}, blocks=[...], subtitles?, transparent?)`. For standard speech karaoke subtitles, pass `subtitles=true` or `subtitles={style: "karaoke"|"clean"|"reels"|"word"|"plain", position?, accent?, script?, source?}` — the renderer burns baseline-locked dark-pill captions automatically without hand-coded HTML. Fix any lint errors returned before re-submitting.
4. **Text in time with a voice:** speech from `generate_speech` keeps the times of its words. Write `const WORDS = {{words:m123}};` in a script and the renderer gets `[{word, start, end}, ...]` in seconds: drive captions and kinetic type from it, add the offset if the audio does not start at zero. For a recording made elsewhere call `transcribe` on it once.
5. **Inspect & iterate surgically:** Review the finished render with `watch_video`. To tweak copy, colors, or timings without rewriting the whole file, call `get_html_video_source(media="m...")` and patch via `render_html_video(base="m...", ops=[...])` or `edits=[...]`.

## Mode B: Prompt-made & prompt-edited motion (`method="generate"` / `"edit"`)
1. **Pick a model & estimate first:** Call `list_models(category="motion")` to see currently available models and their strengths, inspect details with `get_model_params(model=...)`, and check credits with `estimate_generation(type="motion", model=..., duration=...)`. The default model is `claude-sonnet-5-6`; the server never silently swaps your chosen model.
2. **Pre-top-up accounts:** Calls are limited to up to 40 credits before the first top-up. If a model exceeds that cap, the refusal lists the lighter models that fit (`claude-haiku-5-5`, or `gemini-3.8-flash` for short clips) — or write HTML yourself via Mode A.
3. **Generate:** Call `render_html_video(method="generate", prompt=..., duration=15, format="16:9", model="claude-sonnet-5-6", theme_id?, asset_ids?, assets?, transparent?, title?)`. It returns job `kN`; poll with `check_job(job_id="kN")`. Failed or empty renders are not charged.
4. **Edit in plain words:** Call `render_html_video(method="edit", media="m...", instruction=..., model?, theme_id?, asset_ids?)` to patch an existing render's saved HTML without rewriting it from scratch, or drop down to `get_html_video_source(media="m...")` + `base`/`ops`/`edits` for free-of-LLM exact tweaks.
