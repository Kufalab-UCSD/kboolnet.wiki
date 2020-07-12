# TruthTable.R

`TruthTable.R` is a script that creates a table showing the behavior of a given model under all possible combinations of certain inputs and inhibitors.

## Running

Run `TruthTable.R` by sourcing it directly (`./TruthTable.R`) or with `Rscript` (`Rscript ./TruthTable.R`).

Parameters can be set as command-line arguments (`TruthTable.R --arg="value"`) or in a config file (`TruthTable.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `rxnconPath`: Path to directory containing *rxncon* scripts.
- `file`: Path of local master rxncon file
- `driveFile`: File name or path of master rxncon file (on Google Drive)
- `modules`: Comma-separated modules to be loaded from master rxncon file [default: load all modules]
- `minQuality`: Minimum quality for rule to be loaded [default: 0]
- `out`: Folder to which output files will be written [default: `./out/`]
- `inputStimuli`: Comma-separated rxncon names of nodes that serve as stimulus inputs in simulation.
- `inputInhibs`: Comma-separated rxncon names of nodes that serve as inhibitor inputs in simulation.
- `outputs`: Comma-separated rxncon names of nodes that serve as outputs in simulation.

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