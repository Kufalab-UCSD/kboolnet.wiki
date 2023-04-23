# Manual installation
The manual installation of kboolnet consists of three main tasks: 1. installing rxncon and its dependencies, 2. installing the kboolnet R package, and 3. installing the kboolnet scripts.

Manual installation has been tested on the following platforms:
- Windows 10
- Ubuntu 21.10, 20.04.1
- Fedora 37

## Installing rxncon
* Install python3
* Install python3-devel (only needed on linux)
* Install pip (should be installed along with python3, if not follow instructions here: https://pip.pypa.io/en/stable/installing/)
* Install rxncon with `python -m pip install rxncon`
    * There is a known issue with installation of PyEDA, a library rxncon depends on, on Windows. See the installation FAQ for instructions on how to resolve this.

### Installing kboolnet dependencies
* Install openpyxl with `python -m pip install openpyxl`
* Install R 4.0 (https://cran.r-project.org/mirrors.html)
  * Note that both `R-base`/`R-core` AND `R-base-dev`/`R-core-dev` packages are required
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
    * on Ubuntu: `sudo apt install libssl-dev libcurl4-openssl-dev libxml2-dev`
    * on Fedora: `sudo dnf install openssl-devel libcurl-devel  
* Option 1: `BiocManager::install("palmerito0/kboolnet")` (Recommended)
    * Install kboolnet by running `BiocManager::install("palmerito0/kboolnet")` in an R shell 
    * This should automatically resolve dependencies
* Option 2: build from source (only if you want to develop stuff)
    * Install R dependencies with `BiocManager::install(c("numbers", "BoolNet", "googledrive", "tidyr", "dplyr", "ggplot2", "egg", "openxlsx", "optparse", "igraph", "RCy3"))`
    * Clone/otherwise download the repository from https://github.com/palmerito0/kboolnet 
    * Start Rstudio and perform the following steps:
        * create a new project in the kboolnet directory 
        * Build -> Install & Restart
* Optional: Install BioNetGen 2.5.2 by extracting the appropriate archive from https://github.com/RuleWorld/bionetgen/releases/tag/BioNetGen-2.5.2 to any directory
* Run `library(kboolnet)` in an interactive R shell, unless already called by Install & 
* Run `setupKboolnet()` in an R shell and follow the prompts
* Documentation on how to run the scripts can be found here: https://github.com/palmerito0/kboolnet/wiki
* Examples illustrating how almost all parts of the package work are located in ./examples/ within the script install directory

## FAQ/Common Errors

### Unable to install rxncon due to PyEDA compilation failure

One of the packages rxncon depends on, PyEDA, does not compile successfully on Windows. To circumvent this, download a precompiled binary of PyEDA that matches your current python version (execute `python --version` to see which version of python is currently installed) at the following link: https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyeda. The binary can then be installed using pip: `python -m pip install <path to PyEDA binary>`.

### `ERROR: <class 'xlrd.biffh.XLRDError'> Excel xlsx file; not supported`

This error occurs due to the underlying library [xlrd](https://github.com/python-excel/xlrd) dropping support for `xlsx` files since version `2.0.0`. To fix this, either convert `xlsx` files to `xls` or downgrade xlrd to version `1.2.0` by running `python -m pip install xlrd==1.2.0`.

## Running the scripts
* Navigate to directory containing the config file you want to run (e.g. `cd ~/kboolnet_scripts/examples/CXCR4_toy`)
* Run script w/ Rscript: `Rscript ~/kboolnet_scripts/VerifyModel.R VerifyModelConfig.R`
    * replace `~/kboolnet_scripts/` with wherever you installed the scripts when running `setupKboolnet()`
* More details about usage of each script  available on the github wiki https://github.com/palmerito0/kboolnet/wiki 

# Docker container installation

