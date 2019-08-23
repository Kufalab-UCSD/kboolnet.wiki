# AnimatePath.R

`AnimatePath.R` is a script to automatically generate animations based on a _rxncon_ regulatory/species-reaction graph and an attractor/path `.csv` file.

Example animation:

![Example animation](https://media.giphy.com/media/kfFlXvZ8qwNtmAPu40/giphy.gif)

## Dependencies

`AnimatePath.R` depends on two command-line tools to generate the animation from the still frames: `imagemagick` and `ffmpeg`.

## Before running

Before running, you must properly set up Cytoscape to prepare for animation:

1. Open Cytoscape
2. Load desired regulatory/species-reaction graph network (File → Import → Network from File...)
3. Apply the `rxncon2animation` style in the Style tab of the Control Panel (you can load the style using File → Import → Styles from File…)
4. Layout the network (NOTE: Edge routing will always be reset to default due to how Cytoscape's automation API works)
5. Adjust the viewport so that the network fills it as much as possible while still being entirely network is visible. Only what is visible in the viewport will be rendered. If node labels disappear due to too much zoom out, don't worry; they will still be included during rendering.
6. *DO NOT TOUCH CYTOSCAPE ONCE YOU HAVE CORRECTLY ADJUSTED THE VIEWPORT.*

## Running

Run `AnimatePath.R` by sourcing it directly (`./VerifyModel.R`) or with `Rscript` (`Rscript ./VerifyModel.R`).

Parameters can be set as command-line arguments (`VerifyModel.R --arg="value" -a value`).

### Parameters

- `--file` or `-f`: Name of csv file containing path/attractor to be animated.
- `--out` or `-o`: Name of mp4 file to which animation should be written. [default: animation.mp4]
- `--zoom` or `-z`: Zoom factor for Cytoscape render. Higher = higher quality [default: 200]
- `--textsize` or `-t`: Size of frame number label. [default: 50]
