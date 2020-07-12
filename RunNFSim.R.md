# RunNFSim.R

`RunNFSim.R` is a script that automatically creates BNG files from a rxncon model and simulates it under a given combination of stimuli, inhibitors, and knockouts. Adds support for an extra column `!Rate` in both the `ReactionList` and `ContingencyList` which can be used to modify the base reaction rates and reaction rate increases/decreases by contingencies.

## Running

Run `RunNFSim.R` by sourcing it directly (`./RunNFSim.R`) or with `Rscript` (`Rscript ./RunNFSim.R`).

Parameters can be set as command-line arguments (`RunNFSim.R --arg="value"`) or in a config file (`RunNFSim.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `rxnconPath`: Path to directory containing rxncon scripts
- `BNGPath`-Path to BioNetGen install directory
- `file`: Path of local master rxncon file
- `driveFile`: File name or path of master rxncon file (on Google Drive)
- `modules`: Comma-separated modules to be loaded from master rxncon file [default: load all modules]
- `minQuality`: Minimum quality for rule to be loaded [default: 0]
- `out`: Folder to which output files will be written [default: `./out/`]
- `ligands`: Comma-separated rxncon name(s) of ligand component(s) to be toggled in simulation
- `KO`: Comma-separate rxncon names of components to be knocked out in simulation
- `time`: Time to run the simulation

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

`RunNFSim.R` will output the following files:

- `master.xlsx`: rxncon file downloaded from Google Drive
- `modules.xlsx`: rxncon file containing only the modules loaded by `RunNFSim.R`.
- `modules.rnf`, `modules.bngl`, `modules.gdat`, `modules.xml`: Intermediate BNG/NFsim files created by `RunNFSim.R`
- `modules.csv`, `results.pdf`: Output of the simulation