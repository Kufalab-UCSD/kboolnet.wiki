# AnimatePath.R

`AnimatePath.R` is a script to automatically generate animations based on a _rxncon_ regulatory/species-reaction graph and an attractor/path `.csv` file.

Example animation:

![Example animation](https://media.giphy.com/media/kfFlXvZ8qwNtmAPu40/giphy.gif)

## Dependencies

`AnimatePath.R` depends on Cytoscape to display the rxncon network and `imagemagick` to create an animation from the still frames.

## Before running

### Generating input files

The required regulatory graph can be generated using the [[PlotModules.R]] script, or by directly calling the `rxncon2regulatory.py` script on a model `.xlsx` file.

Paths for animation can be generated using [[VerifyModel.R]] or [[BoolNetSim.R]].

### Cytoscape setup

Before running, you must properly set up Cytoscape to prepare for animation:

1. Open Cytoscape
2. Load desired regulatory/species-reaction graph network (File → Import → Network from File...)
3. Apply the `rxncon2animation` style in the Style tab of the Control Panel (you can load the style using File → Import → Styles from File…)
4. Layout the network (NOTE: Edge routing will always be reset to default due to how Cytoscape's automation API works)
5. Adjust the viewport so that the network fills it as much as possible while still being entirely network is visible. Only what is visible in the viewport will be rendered. If node labels disappear due to too much zoom out, don't worry; they will still be included during rendering.
6. *DO NOT TOUCH CYTOSCAPE ONCE YOU HAVE CORRECTLY ADJUSTED THE VIEWPORT.*

## Running

Run `AnimatePath.R` by sourcing it directly (`./AnimatePath.R`) or with `Rscript` (`Rscript ./AnimatePath.R`).

Parameters should be set in a config file (`AnimatePath.R /path/to/config.R`, see below for config file format)


### Parameters

- `file`: Name of csv file containing path/attractor to be animated.
- `out`: Name of mp4 file to which animation should be written. [default: animation.mp4]
- `zoom`: Zoom factor for Cytoscape render. Higher = higher quality [default: 200]
- `textsize`: Size of frame number label. [default: 50]

### Config file

Config files should be `.R` files following this general format:

```R
config <- list(
	arg1 = "string value",
	arg2 = FALSE,
	arg3 = 23
	...
)
```
