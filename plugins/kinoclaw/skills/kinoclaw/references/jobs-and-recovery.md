# Jobs: launching together, waiting, recovering

Images, video, music and renders are jobs. The call answers with `k...` within seconds and the work goes on without the chat.

## Launch
1. Split the plan into independent work and dependent work. Keyframes from the same sheet are independent. A shot that starts from the last frame of the previous clip depends on it.
2. Start all independent jobs back to back, in parallel where the client can. Give every one a `label` the user would recognise: "shot 3", "hook B, bold claim", "hero, warm light". `check_job` and `list_jobs` repeat it.
3. Tools that take a label: `generate_image`, `generate_video`, `generate_music`, `generate_speech`. For the others keep a list "job id, what it is" in your notes.
4. `generate_speech` waits for the file by default. Several lines at once: `wait=false` on each, then collect them together.

## Wait
- `check_job(job_ids=[...], wait_seconds=45)` holds the answer until all jobs are finished or the time is up. Up to 20 ids in one call. Call it again only with the ids that are still running.
- "attempt 2 of 3" and "second route" mean the job is alive: a temporary fault is being repeated on the same model at the same credits. Do not start it again.
- While the rest is rendering, look at what is ready.
- `show_media(job_id)` gives the user a live card. It does not replace `check_job` when the next step needs the file.
- Character swap workflows (`wf...`) are not jobs: `update_video_workflow(action="status")`.

## After an interruption
1. `list_jobs(state="running")`: what is still being made. Wait for those.
2. `list_jobs()`: what has finished, with labels and file ids.
3. Compare with the plan and start only what is missing. A second start of a running job is paid twice.
4. A finished file with no job in the list: `search_assets(query=...)`, newest first.

## Failures
| The error says | Meaning | Do |
| --- | --- | --- |
| `moderation: ...` | The content was refused, nothing charged | Rewrite the prompt or replace the reference. The same call is refused again |
| `duration: ...`, `aspect_ratio: ...`, `image_urls: ...` | The setting does not fit the model, nothing started | Take a value from the list in the answer |
| Failed after all attempts | A fault on the provider's side, credits are back | Tell the user, start again later. Another model only if they choose it |
| Above the per-call limit of a new account | Not topped up yet | A shorter or lower-resolution draft |
| Daily limit | The connection has a limit of its own | Say how much is left (`get_credits_balance`) and what still fits |

One failure never stops the batch: finish the rest, then return to that one item.
