# PlotMatrixComp.R

`PlotMatrixComp.R` is a script to generate plots to compare two paths/attractors.

## Running

Run `PlotMatrixComp.R` by sourcing it directly (`./PlotMatrixComp.R <file1> <file2> <output>`) or with `Rscript` (`Rscript ./PlotMatrixComp.R <file1> <file2> <output>`). `<file1>` and `<file2>` should both be .csv files of `rxncon` paths/attractors. `<output>` is an optional argument that sets the base path for the outputted graphs.

## Output

`PlotMatrixComp.R` will output two files in the current directory: `combined_all.pdf` and `combined_diff.pdf` (if the `<output>` argument was specified, the files will be named `<output>_all.pdf` and `<output>_diff.pdf`). `combined_all.pdf` includes all rows of the paths/attractors, whereas `combined_diff.pdf` includes only those rows which were found to be different between the two paths/attractors.