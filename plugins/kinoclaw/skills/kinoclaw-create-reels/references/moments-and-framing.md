# From one hour to five reels

## A worked example
Transcript, 14:02 to 15:10: the guest explains why she closed a shop that made money.

| Part | Source, s | Words | Place in the reel |
| --- | --- | --- | --- |
| Payoff as a hook | 893.4-896.9 | "I closed it in the best month we ever had." | 1 |
| Setup | 842.1-851.6 | "We had a line outside every morning." | 2 |
| Turn | 866.0-878.2 | "Then I counted my own hours." | 3 |
| Reason | 881.5-892.9 | "I was paid less than the person at the till." | 4 |

Total 36.6 s. The hook is said last and played first. Between setup and turn a repeat was removed.

```json
{"video_url": "m70", "width": 1080, "height": 1920, "captions": {},
 "segments": [
  {"start": 893.4, "end": 896.9, "framing": "crop", "focus_x": 0.38},
  {"start": 842.1, "end": 851.6, "framing": "crop", "focus_x": 0.38},
  {"start": 866.0, "end": 878.2, "framing": "crop", "focus_x": 0.62},
  {"start": 881.5, "end": 892.9, "framing": "crop", "focus_x": 0.38}]}
```

## Framing cases
| Source | Do |
| --- | --- |
| One speaker, static | One `focus_x` for the whole reel; change it slightly between ranges to hide a jump |
| Two people in one wide shot | Crop on the one who speaks, a new range for every change of speaker |
| Two people who talk over each other | `pad`: both stay visible |
| Slides, a screen, a table | `pad` with `pad_color` of the brand; or show the slide for 3 seconds and go back |
| A person who walks | Short ranges with their own `focus_x`; no face tracking |
| Vertical phone video | Nothing to reframe: `framing="crop"`, the middle |
| Low resolution source | A crop from 16:9 to 9:16 uses a third of the width: from 720p it will be soft. Say so, or use `pad` |

## Jump cuts
Two ranges with the same framing jump. Hide it: change `focus_x` by 0.05-0.08, cut on a gesture, or lay a cutaway over the join in `render_html_video`. In a fast talk the jump itself is a style; then make it regular.

## The first two seconds
Speech at once: no logo, no greeting. A line of text over the first shot helps on mute: three to six words that promise the payoff and do not repeat the spoken line. It is made in `render_html_video` with `transparent=true` or over the finished reel.

## Captions
- One look for the whole series: `style: "karaoke"` or `"plain"`.
- A corrected list of words has the form `[{"text": "Kyoto", "start": 843.2, "end": 843.7}]`, in source seconds.
- A word that a cut goes through is dropped from the captions: `dropped_words` in the report shows it. Move the cut into the gap.
- The lower fifth and the right edge are covered by buttons on most platforms.

## Defects
| Symptom | Fix |
| --- | --- |
| A click or a breath at a join | Move the boundary by 0.05-0.1 s into the silence |
| Noise of the hall | `isolate_audio` on the source gives clean speech; put it back in `render_html_video`, or on the finished reel with `add_audio_to_video` only if it was not cut |
| The reel is clear only with the whole talk in mind | Another moment. A caption that explains it does not save it |
| Every reel starts the same | Different kinds of hook: a number, a question, a confession |

## Rights
Guests agree to a recording, not always to a reel. Remind the user once when other people speak in it.
