# PlotPathComp.R

`PlotPathComp.R` is a script to create a plot comparing two paths or attractors. It attempts to align the two attractors to maximize overlap before plotting one attractor blue and the other red, with purple representing the overlap of the two.

## Running

Run `PlotPathComp.R` by sourcing it directly (`./PlotPathComp.R`) or with `Rscript` (`Rscript ./PlotPathComp.R`).

Parameters can be set as command-line arguments (`PlotPathComp.R --arg="value"`) or in a config file (`PlotPathComp.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `pathA`: First of the two paths to be compared.
- `pathB`: Second of the two paths to be compared.
- `path`: Indicate that input files are paths, not attractors. This slightly changes how alignment is performed. [default: FALSE]
- `nodes`: Comma-separated ordered list of nodes to be displayed in the plot. [default: all nodes]
- `out`: Base name for output files. [default: ./combined]
- `nodomains`: Remove domains from the output plot? [default: FALSE]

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

## Output
Output files will be written based on the `out` parameter, which is by default `./combined`.

- `./combined_all.pdf`: Plot of all nodes specified in the `nodes` parameter.
- `./combined_diff.pdf`: Plot of only the nodes that had differences in the two attractors and were specified in the `nodes` parameter.