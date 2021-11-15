# VerifyModel.R

`VerifyModel.R` is a script to automatically perform a simple round of validation on a set of modules with a rxncon "master" list.

![Verification simulation flowchart](https://i.ibb.co/5KjFpwT/image.png)

## Running

Run `VerifyModel.R` by sourcing it directly (`./VerifyModel.R`) or with `Rscript` (`Rscript ./VerifyModel.R`).

Parameters should be set in a config file (`VerifyModel.R /path/to/config.R`, see below for config file format)

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `rxnconPath`: Path to directory containing *rxncon* scripts.
- `file`: Path to master rxncon file.
- `driveFile`: Name or URL of master rxncon file on Google Drive (mutually exclusive with `--file`)
- `modules`: Comma-separated modules to be loaded from master rxncon file. Omit this argument or leave it blank to load all modules.
- `minQuality`: Minimum quality for a rxncon rule to be loaded, default: 0. Rules without a quality tag are always loaded (Is this a good default behavior, or should it be changed?)
- `out`: Folder to which output files will be written, default: `./`
- `rounds`: Maximum number of rounds of simulation VerifyModel.R will perform before stopping (default = 20)
- `runs`: Named 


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

An example of such a config:
```
config <- list(
    file = "model_file.xlsx",
    out = "./VerifyModel_out",
    runs = list(
      default = list(
        toggle = "Ligand"
      ),
      inhibited = list(
        toggle = "Ligand"
        off = "
    )
)
```

See `examples/.../VerifyModelConfig.R` for examples.

## Output

`VerifyModel.R` will output the following files:

