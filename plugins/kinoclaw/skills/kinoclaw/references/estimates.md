# Estimates before anything is paid

`estimate_generation` is free and counts with the same numbers that charge the call. It also checks the settings, so a wrong duration or ratio shows up here and not in the batch.

## One call for the whole plan
Pass `items`, one line per kind of work, each with a `label` and `count`:

```json
{"items": [
  {"label": "sheet", "type": "character_sheet"},
  {"label": "keyframes", "type": "image", "model": "<image model>", "count": 6},
  {"label": "shots", "type": "video", "model": "<video model>", "duration": 8, "resolution": "720p", "aspect_ratio": "9:16", "reference_images": 2, "count": 6},
  {"label": "voice", "type": "speech", "voice_id": "<voice>", "text": "<the script>"},
  {"label": "score", "type": "music"}
]}
```

| Work | Fields that change the number |
| --- | --- |
| New clip | `model`, `duration`, `resolution`, `audio`, `reference_images` |
| Work on a finished clip | the same plus `operation` and `source_seconds`: several models charge the seconds of the source too, the note in the answer says so |
| Picture | `model` (the size is part of most IDs), `count` |
| Speech | `text` or `characters`, `voice_id` or `model`, `extras.takes` |
| Sound effect | `duration` when the length is exact |
| Own voices | `type`: `voice_design`, `voice_clone`, `voice_change`, `isolate_audio`; the last two with `source_seconds` |

## Read the answer
- `total_credits` against `available_balance` and `daily_limit_remaining`; `enough` and `blockers` say it in words.
- `cheaper_options` names the line that weighs most and what could replace it. Offer it, do not apply it silently.
- `over_call_limit` on a line: an account without a top-up cannot run that line. Plan a smaller one.
- Not in the total: joins, captions, renders, transcripts and reviews. They are charged by actual length when they run, a small tail next to video.

## Tell the user
One short table: what is made, how many, the credits per tier, the total, what remains on the balance. Then one question: which tier. Leave some credits for re-shoots: not every generated clip is right the first time. After the work say what was really spent; `manage_account` has the history.
