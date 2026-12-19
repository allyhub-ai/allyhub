# references/video.md

A video is a module listed in `allyhub.yaml`. Its script, which it names, holds its words, a file per language. A **part** is a stretch of the video, what video tools often call a scene.

## Where to look

| To                             | Commands                  | SDK docs                                                       |
| ------------------------------ | ------------------------- | -------------------------------------------------------------- |
| Make a video or a batch of ads | `allyhub help video`      | `video.md`, `layers.md`, `speech.md`, `sound.md`, `batches.md` |
| Cut recorded footage           | `allyhub help footage`    | `footage.md`, `speech.md`                                      |
| Study reference videos         | `allyhub help references` |                                                                |
| Show a photo or a plate        |                           | `pictures.md`                                                  |

Those help pages print where the SDK's docs are. Read the ones the video needs before writing it.

A still, a photo or a generated plate, is placed at a focal point (`pictures.md`). Words, a logo or a price go in code over it, where they stay sharp and editable.

## Ready-made

`allyhub add search --type component` lists the starter components: captions timed to words, callouts, charts, code panels and screen demos. `allyhub add component/<name>` copies one into `components/`, and the copy is the project's.

- A product's interface acted on (a cursor that clicks, typing, a camera in on each action): `component/screen-demo`, built from the project's own UI components. Each step names the element it acts on, and the cursor lands inside it wherever the layout or the camera has put it.
- A mark on something (a box, a highlight, a label, a line to it): `component/callout`, given the element. It measures the element every frame and stays on it.

A video can be shown in a 3D room, as if filmed on a phone held to a monitor or laptop with the product's interface on it. Ready-made sceneries: [3d.md](3d.md).

## Voice

A line's length is measured from its sound; with no voice yet, from its text, estimated. A changed line is a new voice file, made again, which spends credits.

In AllyHub Studio, its cloud tools speak a script in a voice you choose or in the voice of a recording, and make a music track or a sound effect. A say's voice is its voice tool's (`speak` unless the say names another), made with `call` into the file `allyhub inspect timeline` names for it; the film plays it once it is there (the SDK's speech docs).

## What the cloud tools measure

A say's voice and its word times, a recording's words, the text on a reference's screen, and a video's face track and person matte are made by AllyHub's cloud tools, which an agent in AllyHub Studio calls (`find`, then `call`). The CLI reaches no cloud: `allyhub words`, `allyhub reference` and a render name each call they lack, its tool, its input and the file its result goes to, as `call` takes them, and read what the calls made.

## Music and sound effects

- **Music**: write it yourself, or, in AllyHub Studio, generate a track with its cloud tools.
- **Sound effects**: the built-in ones, your own audio files or generated ones, as the SDK's `sound.md` says.

## See and measure

| To see                                                              | Run                                                   |
| ------------------------------------------------------------------- | ----------------------------------------------------- |
| Every part's still, any moment, a stretch as a clip, the text boxes | `allyhub frames <item>`                               |
| Each cut, with its frames, sound and words                          | `allyhub frames cuts`                                 |
| The check's facts, by kind, part and time                           | `allyhub inspect`, with `--kind`                      |
| Layout and every text block                                         | `allyhub inspect layout`                              |
| Text against the pixels behind it (contrast)                        | `allyhub inspect contrast`                            |
| Parts, layers, speech and sound, drawn nowhere                      | `allyhub inspect timeline`                            |
| Joins and the loop                                                  | `allyhub inspect seams`, `loop`                       |
| Loudness, the mix, silences and pace                                | `allyhub audio`                                       |
| A recording's words and what a cut keeps                            | `allyhub words`, `allyhub words edits`                |
| A piece against a reference video                                   | `allyhub reference compare`, `allyhub frames compare` |

## Costs

A cloud tool's description ends with what a call costs, in credits, such as credits a second of video; a generated picture, video or talking photo costs the most. Every call spends the day's credits first, then the month's, then purchased credits.

`allyhub inspect combos` gives a batch's combos.
