# PlotPath.R

`PlotPath.R` is a script that serves as a command-line wrapper for the `plotPath` function (with some additional functionality).

## Running

Run `PlotPath.R` by sourcing it directly (`./PlotPath.R`) or with `Rscript` (`Rscript ./PlotPath.R`).

Parameters can be set as command-line arguments (`PlotPath.R --arg="value"`) or in a config file (`PlotPath.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `file`: Name of csv file containing path/attractor to be plotted
- `nodes`: Comma-separated list of nodes to be displayed in the plot. [default: all nodes]
- `out`: Name of PDF file to which plot should be written. [default: `./plot.PDF`]
- `nodomains`: Remove domains from the output plot? [default: FALSE]
- `ratio`: Width:height ratio of the tiles in the graph. [default: 0.8]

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