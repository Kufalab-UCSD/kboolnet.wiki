# PlotModules.R

`PlotModules.R` is a script that plots all (or some) of the modules in a rxncon model and outputs a `csv` file identifying which rules belong to which modules, which can be imported into Cytoscape for easy formatting of the model plot.

## Running

Run `PlotModules.R` by sourcing it directly (`./PlotModules.R`) or with `Rscript` (`Rscript ./PlotModules.R`).

Parameters can be set as command-line arguments (`PlotModules.R --arg="value"`) or in a config file (`PlotModules.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `rxnconPath`: Path to directory containing rxncon scripts
- `file`: Path of local master rxncon file
- `driveFile`: File name or path of master rxncon file (on Google Drive)
- `modules`: Comma-separated modules to be loaded from master rxncon file [default: load all modules]
- `minQuality`: Minimum quality for rule to be loaded [default: 0]
- `out`: Folder to which output files will be written [default: `./out/`]
- `no-domains`: Remove domains from graph outputs [default: don't remove]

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

`PlotModules.R` will output the following files:

- `master.xlsx`: rxncon file downloaded from Google Drive
- `all_modules.xlsx`: rxncon file containing only the modules loaded by `RunNFSim.R`
- `node_modules.csv`: File identifying to which module(s) each node belongs
- For each module selected:
  - `module_<name>.xlsx`: rxncon file containing only the given module
  - `module_<name>.xgmml`: Plot of the given module