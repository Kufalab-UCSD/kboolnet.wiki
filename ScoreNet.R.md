# ScoreNet.R

![image](https://user-images.githubusercontent.com/5355463/234767536-52f1f81f-de14-4453-9ff2-4ef414b6ee46.png)


`ScoreNet.R` is a script to automatically score a _rxncon_ model based on data provided in a MIDAS-format Excel file. 

## Experimental database format

### Sheets
The Excel/Google Sheets file should be composed of one treatment definition sheet (titled TreatmentDefs) and as many experimental data sheets as desired (recommended: one sheet per article).

### TreatmentDefs Sheet

The TreatmentDefs sheet can be used to define the different types of treatments that were applied. The TreatmentDefs sheet should include five (5) columns: `!Name`, `!Type`, `!Nodes`, `!Components`, and `!Notes`. For each entry in the sheet, values must be provided for `!Name` and `!Type` columns and at least one of the `!Nodes` or `!Component` columns.

|  Column |  Description |
|---|---|
| `!Name`  | Name of the treatment. This name should be unique and will be used to identify the treatment in experimental data sheets.  |
| `!Type` | The type of treatment being applied. Can be one of three types: 1. KO/Knockout: Knockdown/knockout of a component. The corresponding nodes will be permanently fixed off before simulation. 2. Inhib/Inhibition/I: Inhibitor of a reaction. The corresponding nodes will be fixed off during the “inhibition only” and “both” rounds of simulation. 3. Stim/Stimulus/S: Stimulus. These nodes will be turned on during the “stimulus only” and “both” rounds of simulation. |
| `!Nodes` | Comma-separated list specifying rxncon nodes or components that are modulated by the treatment. |
| `!Notes` | Optional |

#### Example TreatmentDefs Sheet

| !Name      | !Type     | !Nodes                    | !Notes                                  |
|------------|-----------|---------------------------|-----------------------------------------|
| Wortmannin | Inhibitor | PI3K1*_syn_PIP3           |                                         |
| PTX        | Inhibitor | Gai_[CCR2]_ppi_CCR2_[Gai] | Pertussis Toxin                         |
| CCL2       | Stimulus  | CCL2                      |                                         |
| RacDN      | KO        | Rac_[(GnP)]-{gtp}         | Double-negative form of Rac smallGTPase |

### Experimental Data Sheets
Each experimental data sheet consists of one or more tables in which experimental data is stored. These tables should be preceded by a row with left-most cell containing the value `TH:name`. The name field is optional but highly recommended.

Each sub-table should begin with a row of headers identifying each column in the subtable. Three types of headers are possible: TR, DA, and DV. Any additional headers can be used for notes/comments and will be ignored.

| Column       | Description                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `TR:name:note` | Presence (1) or absence (0) of a given treatment. `name`: Name of the treatment being applied (as defined in the TreatmentDefs sheet). `note`: Optional note. |
| `DA`           | Data acquisition time values.                                                                                                                             |
| `DV:node:note` | Value of measurement. Should range from 0 to 1. Can be left blank. `node`: rxncon node corresponding to experimental measurement. `note`: Optional note.      |

#### Example Experimental Data Table
| TH:ExampleTable |          |                     |    |                |
|-----------------|----------|---------------------|----|----------------|
| TR:CCL2         | TR:RacDN | TR:Wortmannin:100um | DA | DV:[Migration] |
|               1 |        0 |                   0 |  0 |              0 |
|               1 |        1 |                   0 |  0 |              0 |
|               1 |        0 |                   0 |  1 |              1 |
|               1 |        1 |                   0 |  1 |            0.4 |
|               1 |        0 |                   0 |  0 |              0 |
|               1 |        0 |                   1 |  0 |              0 |
|               1 |        0 |                   0 |  1 |              1 |
|               1 |        0 |                   1 |  1 |              0 |

### Note: * operator for rxncon node matching (treatment or DV)
At times, it may be necessary to match multiple rxncon nodes that are closely related (e.g. when inhibiting a protein kinase that phosphorylates many substrates). In that case, it is possible to use the wildcard (\*) operator. This operator matches any string in its place in a non-greedy way (effectively the same as .\*? in regex).

Examples:
- Src\_p+\_\* is equivalent to: Src\_p+\_Shc\_[(P)], Src\_p+\_Raf\_[(Y341)], Src\_p+\_Pyk2\_[(P)], Src\_p+\_ELMO1\_[(P)], Src\_p+\_PI3K1A\_[p85(Y688)], and Src\_p+\_FAK\_[(P)]
- Akt_[*]-{p} is equivalent to: Akt_[(T308)]-{p} and Akt_[(S473)]-{p}


## Running

Run `ScoreNet.R` by sourcing it directly (`./ScoreNet.R`) or with `Rscript` (`Rscript ./ScoreNetMIDAS.R`).

Parameters should be set in a config file (`ScoreNet.R /path/to/config.R`, see below for config file format).

### Parameters

- `kboolnetPath`: Root directory of the kboolnet repository
- `rxnconFile`: Path to master rxncon file (local)
- `rxnconDriveFile`: Name or URL of master rxncon file (on Google Drive)
- `modules`: Comma-separated modules to be loaded from master rxncon file. Omit this argument or leave it blank to load all modules.
- `minQuality`: Minimum quality for a rxncon rule to be loaded, default: 0
- `MIDASFile`: Path to MIDAS file (local)
- `MIDASDriveFile`: Name or URL of MIDAS file (on Google Drive)
- `out`: Folder to which output files will be written, default: `./`
- `celltype`: List of cell types to load from the MIDAS database. Default: all cell types
- `normalize`: Normalize simulation outputs to be between 0 and 1 by dividing by the maximum value for each output across all conditions.
- `initState`: Path to `csv` file containing the initial state for simulations. Default: the "neutral" state automatically generated by _rxncon_
- `width`, `height`: Width and height in inches of the output `pdf`
- `pretreat`: If `TRUE`, simulates with inhibitors/KOs prior to simulating with ligands. 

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

`ScoreNetMIDAS.R` will output the calculated score on the command line, as well as the following files:

- `master.xlsx`: rxncon file downloaded from Google Drive
- `modules.xlsx`: rxncon file containing only the modules loaded by `VerifyModel.R`.
- `modules.boolnet`, `modules_initial_vals.csv`, `modules_symbols.csv`: BoolNet files generated by `rxncon2boolnet.py`
- `Experimental_MIDAS.pdf` and `Experimental_MIDAS.rds`: Plot and R object holding the MIDAS list for the raw experimental data.
- `Experimental_Averaged_MIDAS.pdf` and `Experimental_Averaged_MIDAS.rds`: Plot and R object holding the MIDAS list for experimental data with all timepoints after t = 0 averaged to a single point, t = 1.
- `Simulation_MIDAS.pdf` and `Simulation_MIDAS.rds`: Plot and R object holding the MIDAS list for the simulation data.
- `Comparison_MIDAS.pdf`: Averaged experimental data (black) and simulation data (red) on a single plot.

