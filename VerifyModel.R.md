# VerifyModel.R

`VerifyModel.R` is a script to automatically perform a simple round of validation on a set of modules with a rxncon "master" list.

![Verification simulation flowchart](https://i.ibb.co/5KjFpwT/image.png)

## Running

Run `VerifyModel.R` by sourcing it directly (`./VerifyModel.R`) or with `Rscript` (`Rscript ./VerifyModel.R`).

Parameters can be set as command-line arguments (`VerifyModel.R --arg="value"`) or in a config file (`VerifyModel.R --config="/path/to/config.R"`, see below for config file format). Command-line arguments override parameters set in the config file.

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `file`: Path of local master rxncon file (mutually exclusive with `--driveFile`)
- `nodes`: Comma-separated list of nodes to be displayed in the plot. [default: all nodes]
- `out`: Name of PDF file to which plot should be written. [default: `./plot.PDF`]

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