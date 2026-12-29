# references/video.md

A video is a module listed in `allyhub.yaml`. Its script, which it names, holds its words, a file per language. A **part** is a stretch of the video, what video tools often call a scene.

## Where to look

| To                             | Commands                  | SDK docs                                          |
| ------------------------------ | ------------------------- | ------------------------------------------------- |
| Make a video or a batch of ads | `allyhub help video`      | `video.md`, `layers.md`, `sound.md`, `batches.md` |
| Cut recorded footage           | `allyhub help footage`    | `footage.md`, `video.md`                          |
| Study reference videos         | `allyhub help references` |                                                   |
| Show a photo or a plate        |                           | `pictures.md`                                     |

Those help pages print where the SDK's docs are. Read the ones the video needs before writing it.

A still, a photo or a generated plate, is placed at a focal point (`pictures.md`). Words, a logo or a price go in code over it, where they stay sharp and editable.

## Ready-made

`allyhub add search --type component` lists the starter components: captions timed to words, callouts, charts, code panels and screen demos. `allyhub add component/<name>` copies one into `components/`, and the copy is the project's.

- A product's interface acted on (a cursor that clicks, typing, a camera in on each action): `component/screen-demo`, built from the project's own UI components. Each step names the element it acts on, and the cursor lands inside it wherever the layout or the camera has put it.
- A mark on something (a box, a highlight, a label, a line to it): `component/callout`, given the element. It measures the element every frame and stays on it.

A video can be shown in a 3D room, as if filmed on a phone held to a monitor or laptop with the product's interface on it. Ready-made sceneries: [3d.md](3d.md).

## Voice

A voice is a file. `call` the service `speak` (or `clone-voice`, a recording's voice): in the AllyHub app with `file` in the project; outside it, through the `allyhub` MCP server, saving the file it links into the project. The video plays it with `take(file)`, its words timing the part.

## What AllyHub's services measure

A recording's words, the text on a reference's screen, and a video's face track and person matte are made by AllyHub's services, which an agent calls (`find`, then `call`): in the AllyHub app with its own tools, outside it through the `allyhub` MCP server, where a file is given as an https link. The CLI reaches no cloud: `allyhub words`, `allyhub reference` and a render name each call they lack, its service, its input and the file its result goes to, as `call` takes them, and read what the calls made.

## Music and sound effects

- **Music**: write it yourself, or generate a track with AllyHub's services.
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

A service's description ends with what a call costs, in credits, such as credits a second of video; a generated picture, video or talking photo costs the most. Every call spends the day's credits first, then the month's, then purchased credits.

`allyhub inspect combos` gives a batch's combos.
