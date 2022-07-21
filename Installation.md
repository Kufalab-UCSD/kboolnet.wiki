# Installation
* Install python3
* Install pip (should be pre-installed, if not follow instructions here: https://pip.pypa.io/en/stable/installing/)
* Install rxncon with `python -m pip install rxncon` (some issues may arise on Windows, see the following following for instructions on how to resolve them: https://rxncon.org/download_rxncon.html)
* Install openpyxl with `python -m pip install openpyxl`
* Install R 4.0 (https://cran.r-project.org/mirrors.html)
* Set up build environment
    * Install Rtools40 (https://cran.r-project.org/bin/windows/Rtools/, only needed on Windows)
    * Install Xcode from the App Store (only needed on macOS)
    * Install Rstudio (https://www.rstudio.com/products/rstudio/download/)
        * You should now be able to open RStudio and run R commands in the terminal window
    * Install `BiocManager` package by running the following in an R shell:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("remotes")
```
* Install system libraries: `libssl`, `libcurl4`, and `libxml2` (only needed on linux)
    * e.g. on Ubuntu: `sudo apt install libssl-dev libcurl4-openssl-dev libxml2-dev`
* Option 1: `BiocManager::install("palmerito0/kboolnet")` (Recommended)
    * Install kboolnet by running `BiocManager::install("palmerito0/kboolnet")` in an R shell 
    * This should automatically resolve dependencies
* Option 2: build from source (only if you want to develop stuff)
    * Install R dependencies with `BiocManager::install(c("numbers", "BoolNet", "googledrive", "tidyr", "dplyr", "ggplot2", "egg", "openxlsx", "optparse", "igraph", "RCy3"))`
    * Clone/otherwise download the repository from https://github.com/palmerito0/kboolnet 
    * Start Rstudio and perform the following steps:
        * create a new project in the kboolnet directory 
        * Build -> Install & Restart
Restart
* Optional: Install BioNetGen 2.5.2 by extracting the appropriate archive from https://github.com/RuleWorld/bionetgen/releases/tag/BioNetGen-2.5.2 to any directory
* Run `library(kboolnet)` in an interactive R shell, unless already called by Install & 
* Run `setupKboolnet()` in an R shell and follow the prompts
* Documentation on how to run the scripts can be found here: https://github.com/palmerito0/kboolnet/wiki
* Examples illustrating how almost all parts of the package work are located in ./examples/ within the script install directory

# FAQ/Common Errors

### `ERROR: <class 'xlrd.biffh.XLRDError'> Excel xlsx file; not supported`

This error occurs due to the underlying library [xlrd](https://github.com/python-excel/xlrd) dropping support for `xlsx` files since version `2.0.0`. To fix this, either convert `xlsx` files to `xls` or downgrade xlrd to version `1.2.0` by running `python -m pip install xlrd==1.2.0`.

# Running scripts
* Navigate to directory containing the config file you want to run (e.g. `cd ~/kboolnet_scripts/examples/CXCR4_toy`)
* Run script w/ Rscript: `Rscript ~/kboolnet_scripts/VerifyModel.R VerifyModelConfig.R`
    * replace `~/kboolnet_scripts/` with wherever you installed the scripts when running `setupKboolnet()`
* More details about usage of each script  available on the github wiki https://github.com/palmerito0/kboolnet/wiki 
