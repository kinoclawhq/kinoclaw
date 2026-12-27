# Model limits in one place

Use this table to shorten the choice, then confirm with `list_models` and `get_model_params`: models come and go, and the live answer wins over this page. Credits are not here on purpose: `estimate_generation` has the current ones.

## How to choose by limits
1. Cross out by length: a shot of 20 seconds leaves few models. Two shots of 10 are usually better than one of 20.
2. Then by what holds the identity: several pictures (`image_urls`) or one approved start frame (`image_url`). They do not go together in one call.
3. Then by sound. `list_models(category="video")` reports `audio`: `toggle` (native sound, can be switched off with `audio=false`), `always` (native sound is always generated; mute or replace in edit with `add_audio_to_video`), or `none` (silent model, e.g. Seedance 1 Pro Fast). `supports_audio` is `true` for both `toggle` and `always`. A line spoken on camera needs a model whose guide praises speech.
4. Then by resolution. The draft and the final of one model look more alike than two models.
5. A model that takes one picture animates it: pass it as `image_url`.

Extending gives only the new part; join it to the source with `merge_media`. Models with `edit` often charge the seconds of the source as well.

Voices, music and effects: `list_models(category="speech")` and `list_models(category="audio")`.

<!--limits-->
Taken from the live catalog on 26 December 2026.

### Video
| Model ID | Seconds | Resolutions | Pictures in `image_urls` | Start and end frame together | `audio` | Work on a finished clip |
| --- | --- | --- | --- | --- | --- | --- |
| `gemini_omni_flash_1_1` | 4, 6, 8, 10 | 360p, 720p, 1080p, 4k | 7 | yes | always | no |
| `gemini_omni_flash_1_2` | 3-15 | 360p, 720p, 1080p, 4k | 6 | yes | always | edit up to 15 s |
| `gemini_omni_video` | 4, 6, 8, 10 | 720p, 1080p, 4k | 7 | no | always | no |
| `happywan` | 3-45 | 480P, 720P, 1080P | 10 | yes | toggle | edit up to 45 s, extend up to 45 s, reference up to 45 s |
| `happywan_prime` | 3-45 | 480P, 720P, 1080P | 10 | yes | toggle | edit up to 45 s, extend up to 45 s, reference up to 45 s |
| `kling_2_6` | 5, 10 | one | 1 | no | toggle | no |
| `kling_4_5_preview` | 3-45 | 480p, 1080p | 1 | yes | always | no |
| `ltx_2_5_fast` | 6, 8, 10, 12, 14, 16, 18, 20 | 720p, 1080p, 1440p | 1 | no | always | no |
| `ltx_2_5_pro` | 6, 8, 10 | 720p, 1080p | 1 | no | always | no |
| `magi_2` | 4-30 | 1080p | 1 | yes | toggle | no |
| `minimax_h3` | 4-15 | 768P, 2K | 4 | yes | always | no |
| `muse_video_2` | 4-30 | 720p | 20 | no | always | edit up to 30 s, reference up to 30 s, extend up to 30 s |
| `pixverse_v7` | 3-60 | 480p, 720p, 1080p, 2k | 1 | no | toggle | no |
| `seedance_2` | 4-15 | 480p, 720p | 9 | yes | toggle | reference up to 15 s |
| `seedance_2_5` | 4-30 | 480p, 720p, 1080p | 30 | yes | toggle | reference up to 30 s |
| `seedance_2_5_flash` | 4-30 | 480p, 720p | 10 | yes | toggle | edit up to 30 s, extend up to 30 s, reference up to 30 s |
| `seedance_2_6` | 4-30 | 720p, 1080p, 4k | 10 | yes | toggle | edit up to 30 s, extend up to 30 s, reference up to 30 s |
| `seedance_2_6_flash` | 4-30 | 720p, 1080p | 10 | yes | toggle | edit up to 30 s, extend up to 30 s, reference up to 30 s |
| `seedance_2_fast` | 4-15 | 480p, 720p | 9 | yes | toggle | reference up to 15 s |
| `seedance_2_mini` | 4-15 | 480p, 720p | 9 | yes | toggle | reference up to 15 s |
| `seedance_v1_pro_fast` | 5, 10 | 720p, 1080p | 1 | no | none | no |
| `veo_3_1` | 8 | 1080p | 3 | yes | always | no |
| `wan_2_6` | 5, 10, 15 | 720p, 1080p | 1 | no | always | no |
| `wan_3_0` | 3-30 | 480P, 720P, 1080P | 10 | yes | toggle | no |
| `wan_3_0_prime` | 3-30 | 480P, 720P, 1080P | 10 | yes | toggle | no |

### Pictures
| Model ID | References | Per call | Transparent background | Larger sizes |
| --- | --- | --- | --- | --- |
| `flux2_flex_1k` | 8 | 4 | no | `flux2_flex_2k` |
| `flux2_pro_1k` | 8 | 4 | no | `flux2_pro_2k` |
| `gpt` | 5 | 1 | no | no |
| `k_flux_3_klein_1k` | 10 | 4 | no | `k_flux_3_klein_2k`, `k_flux_3_klein_4k` |
| `k_gpt_image_2_5_flare_1k` | 16 | 4 | yes | `k_gpt_image_2_5_flare_2k`, `k_gpt_image_2_5_flare_4k` |
| `k_gpt_image_2_5_sunburst_1k` | 16 | 4 | yes | `k_gpt_image_2_5_sunburst_2k`, `k_gpt_image_2_5_sunburst_4k` |
| `k_gpt_image_2_6_economy_1k` | 10 | 4 | yes | no |
| `k_gpt_image_2_6_flare_1k` | 4 | 4 | yes | `k_gpt_image_2_6_flare_2k` |
| `k_gpt_image_2_6_sunburst_1k` | 4 | 4 | yes | `k_gpt_image_2_6_sunburst_2k` |
| `k_ideogram_4_6_dev_2k` | 4 | 4 | no | `k_ideogram_4_6_dev_4k` |
| `k_kling_image_4_0_2k` | 10 | 4 | no | `k_kling_image_4_0_4k` |
| `k_minimax_h3_image_4k` | 4 | 4 | no | no |
| `k_nano_banana_2_1_1k` | 10 | 4 | no | `k_nano_banana_2_1_2k`, `k_nano_banana_2_1_4k` |
| `k_nano_banana_2_1_2k` | 10 | 4 | no | `k_nano_banana_2_1_4k` |
| `k_nano_banana_2_1_4k` | 10 | 4 | no | no |
| `k_nano_banana_2_lite_1k` | 10 | 4 | no | no |
| `k_nano_banana_3_1k` | 14 | 4 | yes | `k_nano_banana_3_2k`, `k_nano_banana_3_4k` |
| `k_seedream_5_5_1k` | 10 | 4 | yes | `k_seedream_5_5_2k` |
| `nano-banana-3` | 14 | 1 | yes | 1K, 2K, 4K, 8K |
| `nano_2_1k` | 8 | 4 | no | `nano_2_2k`, `nano_2_4k` |
| `nano_pro_2k` | 8 | 4 | no | `nano_pro_4k` |
<!--/limits-->
