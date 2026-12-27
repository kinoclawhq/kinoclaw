---
name: kinoclaw-create-character
description: "Create, update, and reuse persistent Characters (c...) with multi-angle studio reference sheets and a bound voice, so the same person or mascot stays consistent across images, video shots, and films. Uses the KinoClaw tools."
---

# Create & Reuse Characters

A Character is a saved identity: a reference sheet, a description and optionally a voice. Every image and video that passes its `c...` ID keeps the same face, body and outfit. Create it once, reuse it everywhere.

## 1. Check before creating
`list_characters()` — never rebuild a Character that is already saved. When the user names one and the match is ambiguous, ask which.

## 2. Create
| The user has | Call | Result |
| --- | --- | --- |
| A photo of the person | `create_character(title, description, image_url=<photo>, generate_sheet=true)` | A sheet whose face follows the photo |
| Only a description | `create_character(title, description, generate_sheet=true)` | A new invented look to approve |
| A finished sheet or approved portrait | `create_character(title, description, image_url=<image>)` | Saved as is, nothing generated |
| A cartoon, anime or mascot style | add `drawn=true` | Illustrated sheet |

- `generate_sheet=true` is one paid image call. The sheet shows the character full body from four sides, eight emotions, head angles, a large portrait, poses, costume details and hands — the same face, hair and outfit in every panel.
- Photorealistic is the default. Set `drawn=true` only when the user asks for an illustrated or animated look.
- Write the description as a casting note: role, age, build, face, hair, the exact outfit with colours and materials, three or four personality traits. The outfit wording here is what you repeat in every shot prompt.
- Bring the user's photo into the library first and use the returned `m...` ID as `image_url`:
  - attached or pasted in ChatGPT → `import_chatgpt_media(media_file, purpose="character reference")`;
  - a public link → `upload_asset(url, type="image")`;
  - a file on the disk you can read → `get_upload_url(file_name)`, then one HTTP PUT;
  - not chosen yet → `import_media(purpose)` opens the file picker, or ask the user to attach the photo to the chat.

## 3. Approve the likeness
Look first: `load_image(image_urls=[<user photo>, <sheet>])` is free and puts both pictures in front of you. Compare face shape, eyes, hair and age, check that every panel is the same person, count fingers, read the costume. Fix an obvious miss before the user sees it, within one retry.

Then show the sheet with `show_media` and get a yes before shooting from it. With two or more candidate sheets use `show_board(multi=false)`: the user ticks one and marks what is off on it. Say honestly that a generated character stays close to a real photo across scenes but is not a pixel copy. If the face is off, regenerate the sheet now: a wrong sheet multiplies into every shot.

## 4. Give it a voice
- Stock voice: `search_voices(language, gender, query)` → `update_character(id, voice_id)`.
- The user's own voice: `clone_voice(audio_url, name, consent=true, character_id)` — only when the user confirms the voice is theirs or the speaker agreed; 10 seconds to 5 minutes of clean speech (`isolate_audio` first if it is noisy).
- A voice made for this character: `design_voice(description, preview_text)` gives three variants; put them on a board, then `design_voice(action="save", voice_id, name, character_id)`.
After that `generate_speech(text, character_id)` always speaks in that voice.

## 5. Use it
| Where | How |
| --- | --- |
| Still images, keyframes | `generate_image(prompt, extras={image_urls: ["c.."]})` |
| Video, model composes the shot | `generate_video(prompt, image_urls=["c.."])` on a multi-reference model |
| Video from an approved keyframe | `generate_video(prompt, image_url=<keyframe>)` — identity is already in the keyframe, do not add references |
| Voice lines | `generate_speech(text, character_id="c..")` |
| Replace a person in existing footage | `generate_video(video_urls=[<clip>], operation="edit", image_urls=["c.."])`, see workflow `swap-characters` |
| Film projects | `create_film_project(character_ids=["c.."])` |

Two characters in one shot: pass both IDs and name who stands where in the prompt. Never ask for the same character twice in one frame.

## 6. Maintain
- New outfit or age: create a second Character ("Mira — winter coat") instead of overwriting the first, so earlier scenes stay reproducible.
- Rename, new description, new sheet or voice: `update_character(id, ...)`.
- `delete_character(id)` only on an explicit request.

## Limits to state up front
- Recognisable public figures and other people's likeness without permission are refused by the video models.
- Some models reject a real person's photo as a start frame; the model's guide in `get_model_params` names the fallback.
