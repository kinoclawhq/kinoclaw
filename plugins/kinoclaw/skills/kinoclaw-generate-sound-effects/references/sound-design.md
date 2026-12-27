# Sound design: prompts, layers, placement

## Prompts by type
| Type | Name in the prompt | Example |
| --- | --- | --- |
| Foley | object, material, force, surface | "Leather boots, slow steps on wet gravel, close microphone, five steps, no music" |
| Impact | body, weight, room, tail | "Deep soft hit, felt mallet on a large drum, short dark tail, no melody" |
| Riser | start, growth, how it ends | "Airy riser, wind and reversed cymbal, grows for two seconds, stops abruptly" |
| Whoosh | speed, size, direction | "Fast light whoosh, thin fabric passing the microphone, half a second" |
| Interface | material of the click, dry | "Soft plastic key press, very short, dry, no echo" |
| Ambience | place, time, distance, density | "Small cafe in the morning, cups and quiet talk far away, no clear words, no music" |

One sound per call. "Rain and a car and a phone" comes back as a blur: make three and balance them yourself.

## Which model
Leave `model` out: an exact length goes to the model that keeps it, everything else to the one that returns two takes. Name it only when the user asks: `sfx/elevenlabs-v3` (0.5-30 s, one take) or `sfx/suno-sounds` (two takes, the length is up to the model).

## A riser that lands on the cut
Take the gap from the edit: the cut is at 7.1 s, the tension starts at 5.2 s, so `duration_seconds=1.9`. Put it at 5.2 and the hit at 7.1 as a separate sound. Two files give control over the moment; one file "riser with a hit" does not.

## Placement in render_html_video
```html
<div data-composition-id="mix" data-start="0" data-duration="8" data-width="1280" data-height="720">
  <video id="v" class="clip" src="assets/cut.mp4" data-start="0" data-duration="8" data-track-index="0" muted playsinline></video>
  <audio id="door" src="assets/door.mp3" data-start="3.4" data-duration="1.2" data-track-index="2" data-volume="0.8"></audio>
  <audio id="hit" src="assets/hit.mp3" data-start="7.1" data-duration="0.9" data-track-index="3" data-volume="0.9"></audio>
</div>
```
with `assets={"assets/cut.mp4": "m10", "assets/door.mp3": "m11", "assets/hit.mp3": "m12"}`. The own sound of the clip is a separate `<audio>` with the same source. Every `<audio>` needs an `id`. Edges: `data-fade-in` and `data-fade-out` in seconds. The full rules: `get_workflow(name="render-html", topic="hyperframes")`.

A multi-hit file: the answer lists the times of the hits. Use one of them with `data-media-start` about 0.02 s before it and a short `data-duration`.

## Levels to start from
| Layer | Volume |
| --- | --- |
| Voice | 1.0 |
| Key effect in a pause of the voice | 0.7-0.9 |
| Effect under the voice | 0.3-0.5 |
| Ambience bed | 0.1-0.2 |
| Music under the voice | 0.15-0.25 |

Judge by the result: `watch_video(question="At which seconds is the voice covered by an effect or by music?")`.

## What usually goes wrong
| Symptom | Fix |
| --- | --- |
| A melody inside the effect | Add "no music, no melody, sound effect only" |
| Voices in the ambience | "no clear words", or a place without people |
| The effect is late | The file starts with silence: `data-media-start`, or an exact shorter length |
| A loop that pulses | Ask for a steady texture without single events: "steady rain", not "rain with thunder" |
| Everything is loud | Remove sounds before lowering them |

Estimate and jobs: `estimate_generation(type="sound_effect", duration=...)`. The tool answers with the finished files, so make effects while video jobs are rendering.
