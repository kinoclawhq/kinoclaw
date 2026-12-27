# KinoClaw for coding agents

KinoClaw is a video studio your assistant can use. Describe the video in the chat and get the finished file: generated shots, a character that stays the same from shot to shot, voiceover, music, captions and the cut.

This repository holds the plugin for Claude, Claude Code, Codex, Cursor and OpenClaw, and the same workflows as plain [agent skills](plugins/kinoclaw/skills). The tools themselves run on the KinoClaw server at `https://kinoclaw.com/mcp`: nothing is installed on your machine and there is no API key to paste. You sign in through the browser once.

## Install

### Claude Code

```bash
claude plugin marketplace add kinoclawhq/kinoclaw
claude plugin install kinoclaw@kinoclaw
```

Start Claude Code, run `/mcp`, choose `kinoclaw` and sign in.

Only the tools, without the skills:

```bash
claude mcp add --transport http kinoclaw https://kinoclaw.com/mcp
```

### Codex

```bash
codex plugin marketplace add kinoclawhq/kinoclaw
codex plugin add kinoclaw@kinoclaw
codex mcp login kinoclaw
```

Only the tools:

```bash
codex mcp add kinoclaw --url https://kinoclaw.com/mcp
```

### Cursor

Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project, then sign in from **Settings → MCP**:

```json
{
  "mcpServers": {
    "kinoclaw": {
      "url": "https://kinoclaw.com/mcp"
    }
  }
}
```

### OpenClaw

```bash
openclaw mcp add kinoclaw --url https://kinoclaw.com/mcp --transport streamable-http --auth oauth
openclaw mcp login kinoclaw
npx skills add kinoclawhq/kinoclaw
```

### Hermes

```bash
hermes mcp add kinoclaw --url https://kinoclaw.com/mcp --auth oauth
```

### Skills only

```bash
npx skills add kinoclawhq/kinoclaw
```

The skills call KinoClaw tools, so connect the server as well.

### Claude and ChatGPT in the browser

Step-by-step instructions are on [kinoclaw.com/connect](https://kinoclaw.com/connect).

## What to ask

- "Show my balance and the video models."
- "Make a 5-second draft clip of a paper boat in the rain."
- "Create a character from this photo and plan a 30-second story with her."
- "Turn this product photo into a vertical ad with a presenter."

## Skills

- [`kinoclaw-ad-variations`](plugins/kinoclaw/skills/kinoclaw-ad-variations/SKILL.md): Make 2-6 versions of one ad for testing: new opening hooks on a proven body, other voices, offers, languages or formats, with one thing changed per version and names that survive in the ad account.
- [`kinoclaw-build-film`](plugins/kinoclaw/skills/kinoclaw-build-film/SKILL.md): Produce a cohesive multi-shot film (30 seconds to several minutes) with recurring characters: script, cast, keyframes, narration-first timing, pilot shot, batch shooting, sound, assembly, captions, and QA.
- [`kinoclaw-clone-voice`](plugins/kinoclaw/skills/kinoclaw-clone-voice/SKILL.md): Give a project its own voice: clone a consenting speaker from a recording, or design a new voice from a description, hear it, bind it to a Character and speak with it.
- [`kinoclaw-create-character`](plugins/kinoclaw/skills/kinoclaw-create-character/SKILL.md): Create, update, and reuse persistent Characters (c...) with multi-angle studio reference sheets and a bound voice, so the same person or mascot stays consistent across images, video shots, and films.
- [`kinoclaw-create-reels`](plugins/kinoclaw/skills/kinoclaw-create-reels/SKILL.md): Turn an interview, podcast, webinar or raw footage into vertical reels: find the moments in the transcript, cut on sentences, reframe by where the speaker stands, caption from the real words, add a hook and quiet music.
- [`kinoclaw-create-ugc-ad`](plugins/kinoclaw/skills/kinoclaw-create-ugc-ad/SKILL.md): Creator-style UGC product ad: testimonial, demo, unboxing or product-only with a voice off camera. Presenter and voice first, then the script by shots, approved keyframes, lip-synced clips, captions and quiet music.
- [`kinoclaw-edit-media`](plugins/kinoclaw/skills/kinoclaw-edit-media/SKILL.md): Edit existing video, audio, and images non-destructively: trim, resize/pad, crop, merge, mix audio, stitch slideshows, burn logos or captions, extract frames, remove backgrounds, clean audio, upscale, and make GIFs.
- [`kinoclaw-generate-image`](plugins/kinoclaw/skills/kinoclaw-generate-image/SKILL.md): Generate new still images or edit existing photos with KinoClaw: model selection, prompting, text accuracy, localized region edits, masked edits, cutouts, layers, SVG vectors, upscaling, and model comparisons.
- [`kinoclaw-generate-music`](plugins/kinoclaw/skills/kinoclaw-generate-music/SKILL.md): Compose songs, jingles, instrumentals and background beds: a brief a musician would understand, lyrics with structure, exclusions, choosing between the two tracks by ear, and fitting the music under a voice and to the length of the video.
- [`kinoclaw-generate-sound-effects`](plugins/kinoclaw/skills/kinoclaw-generate-sound-effects/SKILL.md): Make Foley, ambience, risers, hits and interface sounds: choose between two takes by ear and one take of an exact length, write a physical prompt, put the sound on the right moment of the picture, and check it.
- [`kinoclaw-generate-video`](plugins/kinoclaw/skills/kinoclaw-generate-video/SKILL.md): Generate, animate, or extend AI video clips: choose the model from the live catalog, prepare a keyframe or references, direct one shot per call, draft before the final take, handle talking shots, and verify the result.
- [`kinoclaw-generate-voiceover`](plugins/kinoclaw/skills/kinoclaw-generate-voiceover/SKILL.md): Synthesize natural voiceover or character dialogue: voice discovery, a voice bound to a Character, a script that fits its seconds, style and pace direction, takes, word timings for captions and cuts, and audio QA.
- [`kinoclaw`](plugins/kinoclaw/skills/kinoclaw/SKILL.md): Root router for KinoClaw creative studio: pick the right workflow for images, video, film, ads, HTML motion, voiceover, music, SFX, characters, and editing.
- [`kinoclaw-layered-design`](plugins/kinoclaw/skills/kinoclaw-layered-design/SKILL.md): Turn a flat image, poster, or ad into editable layers: split subject, background, and text into transparent PNGs, re-lay them out without AI redraw, animate them as parallax or kinetic motion, or export a scalable SVG vector.
- [`kinoclaw-plan-video`](plugins/kinoclaw/skills/kinoclaw-plan-video/SKILL.md): Plan a video before spending credits: format, 2-3 concept directions, shot-by-shot list with spoken word budgets, asset checklist, a credit estimate in tiers, and user sign-off.
- [`kinoclaw-product-photoshoot`](plugins/kinoclaw/skills/kinoclaw-product-photoshoot/SKILL.md): Turn one product photo into a consistent set: clean cutout, studio hero, details, scale, lifestyle scenes, ad and marketplace crops, with the shape, label and colour of the real product kept.
- [`kinoclaw-record-screencast`](plugins/kinoclaw/skills/kinoclaw-record-screencast/SKILL.md): Record product demos, UI walkthroughs, and tutorials on a live public URL or inline HTML page with a realistic macOS cursor, glides, circles, zooms, voiceover sync, and an optional circular talking-head avatar PiP in the corner.
- [`kinoclaw-render-html`](plugins/kinoclaw/skills/kinoclaw-render-html/SKILL.md): Render deterministic HTML/CSS still graphics (PNG) or HyperFrames + GSAP motion videos (MP4/WebM) — either by authoring HTML directly with 400+ studio blocks or via prompt-made generate/edit modes.
- [`kinoclaw-swap-characters`](plugins/kinoclaw/skills/kinoclaw-swap-characters/SKILL.md): Replace a person in existing footage with a saved Character while the motion, camera and background stay, or keep one Character the same across shots made separately.

## Credits and privacy

Generations use the credit balance of your KinoClaw account. New accounts start with free credits, and you set a daily limit for every assistant you connect. Files you generate or upload stay in your own library.

[Credits](https://kinoclaw.com/credits) · [Privacy](https://kinoclaw.com/privacy) · [Terms](https://kinoclaw.com/terms) · [Support](https://kinoclaw.com/support)

## License

[MIT](LICENSE). The license covers this repository, not the KinoClaw service.
