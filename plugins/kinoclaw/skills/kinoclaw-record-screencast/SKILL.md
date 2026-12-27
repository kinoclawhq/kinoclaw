---
name: kinoclaw-record-screencast
description: "Record product demos, UI walkthroughs, and tutorials on a live public URL or inline HTML page with a realistic macOS cursor, glides, circles, zooms, voiceover sync, and an optional circular talking-head avatar PiP in the corner. Uses the KinoClaw tools."
---

# Record a Screencast

`record_screencast` runs headless Chromium in the cloud with a 6-state macOS SVG cursor, human cursor physics (`glide`, `click`, `circle`, `type`, `zoom`), smart dead-zone camera, voiceover sync, and an optional circular presenter avatar (`avatar`) composited right into the corner.

## When to use it
- **Product & feature demos:** show a real website (`url`) or a clean interactive mockup (`html`) with cursor movement, highlights, and zooms.
- **Screencast + presenter PiP:** pass a talking-head video clip (or portrait still) in `avatar.media` to put a circular presenter bubble in the corner — with their lip-synced voice kept automatically.
- **Tutorials & walkthroughs:** 16:9 for YouTube/landing pages (with optional `chapters`), 9:16 for Reels/Shorts (smart camera follows the cursor automatically; optional `badges`).
- **Not for pure motion graphics:** use `render_html_video` for kinetic typography, title cards, and GSAP animations without browser cursor interaction.

## URL vs inline HTML
- **Public website (`url`):** works for any publicly reachable `http(s)://` page or Anyone-Editor Google Sheet. Private/logged-in pages and localhost URLs are blocked.
- **Logged-in app, prototype, or custom UI (`html`):** build a clean self-contained HTML/CSS/JS mockup of the exact screen (with clickable buttons, hover states, and real copy) and pass it in `html`. Every `glide`, `click`, `circle`, `type`, and `zoom` step works identically on `html`.

## Workflow
1. **Estimate first:** `estimate_generation(type="screencast", duration=...)` (plus any voiceover or talking-head avatar clip you plan to generate).
2. **Prepare optional presenter or voiceover:**
   - Talking-head PiP: generate a 4-8 s clip of the Character speaking directly to camera (`generate_video`), or reuse an approved clip (`m...`). Pass it as `avatar={"media": "m...", "position": "bottom_right", "size_percent": 22}`.
   - Voiceover only: generate speech with `generate_speech` and pass its `m...` ID in `voice`.
3. **Script the browser steps:** start with a short beat/pause on the initial screen (`wait: 0.8`), then `glide` to a target, `zoom` in on key UI, `circle` or `click` the action, `wait` 1.0-1.5 s so the viewer reads the result, then `unzoom`. Keep the corner where `avatar` sits clear of critical buttons.
4. **Record:** call `record_screencast(url | html, format="16:9", steps=[...], voice?, avatar?, chapters?, badges?, duration?, title?)`. It returns job `kN`; wait with `check_job(job_id="kN", wait_seconds=45)`.
5. **Inspect before delivery:** call `watch_video` on the resulting `m...` (check cursor alignment, zoom timing, legibility, and that the avatar circle does not cover key text), then `show_media`.

More details on step operations, `avatar` options, and common pitfalls: `get_workflow(name="record-screencast", topic="steps-and-avatar")`.
