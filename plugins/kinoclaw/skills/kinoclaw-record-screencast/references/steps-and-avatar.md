# Screencast Steps & Circular Avatar Reference

## Step operations (`steps`)
Pass an ordered list of step objects. Coordinates `(x, y)` are in viewport CSS pixels (default 16:9 viewport is `1440x810`, 9:16 is `1280x1460`, 1:1 is `1080x1080`). You can also target elements by CSS `selector` instead of raw coordinates where supported.

| `op` | Key fields | What it does |
| --- | --- | --- |
| `wait` | `seconds` (or `ms`) | Hold on the current screen so the viewer can read |
| `glide` | `x, y` or `selector`, `duration?` | Organic curved cursor move to target |
| `click` | `x, y` or `selector` | Move if needed, show click ripple, click element |
| `double_click` | `x, y` or `selector` | Double click |
| `circle` | `x, y` or `selector`, `rx?, ry?, loops?` | Hand-drawn circling highlight around a UI element |
| `type` | `text`, `selector?`, `delay_ms?` | Realistic character-by-character typing |
| `press` | `key` (e.g. `Enter`, `Tab`) | Press a keyboard key |
| `scroll` | `dy` (or `dx`), `steps?` | Smooth page scroll |
| `zoom` | `scale` (e.g. `1.8`), `x, y` or `selector`, `duration?` | Smooth camera zoom into the area of interest (16:9) |
| `unzoom` | `duration?` | Return smoothly to 1.0x full frame |
| `beat` | `name` | Mark a named timestamp for pacing/alignment |
| `eval` | `js` | Set a UI state on the page before the next step, e.g. open a panel |

## Circular PiP avatar (`avatar`)
Overlay a talking-head video or portrait image directly inside `record_screencast` — no separate compositing pass needed:

```json
{
  "media": "m123",
  "position": "bottom_right",
  "size_percent": 22,
  "margin_px": 36,
  "from": 0,
  "border_px": 4,
  "border_color": "#ffffff",
  "include_audio": true,
  "volume": 1.0
}
```

- **Audio rules:** if `avatar.media` is a talking-head video with `include_audio=true` (default) and no `voice` is passed, the avatar's own lip-synced audio becomes the screencast soundtrack automatically. If both `voice` and `avatar` audio are enabled, they are mixed together with `avatar.from` delay applied cleanly.
- **Sizing:** `20-24%` works best in 16:9 (`~220-260 px` circle); keep the chosen corner free of primary buttons.
- **Timing:** set `from` / `to` to bring the presenter in for a 4-6 s callout mid-screencast (smooth 0.22 s fade-in/out).

## Combining screencast with a larger film
A screencast returns a standard `m...` MP4. Splice it directly into a film with `stitch_clips` or `merge_media` (set `video_fit="crop"` or match `format="16:9"`), or place it inside `render_html_video` for animated callouts and transitions.
