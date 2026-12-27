# KinoClaw

A video studio for your assistant. Describe the video and get the finished file back: generated shots, a character that stays the same from shot to shot, voiceover, music, captions and the cut.

The plugin has two parts:

- **The KinoClaw connector** (`https://kinoclaw.com/mcp`) with tools for video, images, voice, music, sound effects, editing, HTML motion graphics, characters and your media library.
- **19 skills** that lead the assistant through the work: plan and estimate first, draft before the final take, check the result before showing it.

## Set up

In Claude Code run:

```
/plugin install kinoclaw --marketplace kinoclawhq/kinoclaw
```

Then sign in to KinoClaw: `/mcp` → `kinoclaw`. You need a KinoClaw account; a new one starts with free credits. There is no API key and nothing runs on your computer.

## Try it

- "Show my balance and the video models."
- "Make a 5-second draft clip of a paper boat in the rain."
- "Create a character from this photo and plan a 30-second story with her."

## What it costs and where files go

Generations use the credit balance of your KinoClaw account, within the daily limit you set for the assistant. A request that the balance does not cover is refused. Results are saved in your KinoClaw library. The connector sends KinoClaw the prompts and the files you ask it to work with.

Help: [kinoclaw.com/support](https://kinoclaw.com/support) · [Privacy](https://kinoclaw.com/privacy) · [Terms](https://kinoclaw.com/terms)
