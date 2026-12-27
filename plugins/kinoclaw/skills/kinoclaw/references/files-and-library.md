# Files of the user and the library

## In
The table in the main workflow says which tool takes a file from where. Limits to know before asking for a file:

| | |
| --- | --- |
| Size | up to 100 MB per file |
| Types by upload link | png, jpg, webp, gif, mp4, mov, webm, mp3, wav, m4a, ogg |
| Upload link | lives 15 minutes, one PUT, the ID is `item.id` in the answer |
| Links | TikTok, Google Drive and direct files work in `transcribe`; YouTube does not give files, ask for the original |
| A larger recording | ask for a cut of the needed part or a smaller export |

A real logo, a real product, a real person: always the user's file, never a picture drawn from a description.

## Look before using
- Picture: `load_image` (free, up to 4 at once). Light, sharpness, what is cut off, whether text is readable.
- Video: `extract_frames(mode="timeline")`, then `load_image` on the contact sheet. It costs less than a review and answers most questions about framing.
- Recording: the length and whether there is speech come with `transcribe`; noise and room sound are heard by `listen_audio`.

## Keep order
- A file made for a project gets a name and tags as soon as it is approved: `update_asset(id, name="Hook B, bold claim", tags=["spring-ad", "hook"])`. `tags` replaces the old list.
- Find by tag: `search_assets(tags=["spring-ad"])`. Reuse beats a new generation.
- Edits never overwrite the source, each one is a new `m...`. Keep the IDs of the approved versions, not of the last ones.
- `delete_asset` only when the user asks.
