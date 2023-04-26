The kboolnet package and associated dependencies can be installed locally/manually or can be accessed via a prebuilt Docker container.

# Local/manual installation
The installation of kboolnet consists of three main tasks: 1. installing rxncon and its dependencies, 2. installing the kboolnet R package, and 3. setting up the kboolnet package.

Manual installation has been tested on the following platforms:
- Windows 10
- Ubuntu 22.04.2, 21.10, 20.04.1
- Fedora 37
- CentOS 7
- MacOS 13.2.1

## Installing rxncon
* Install python3
* Install python3-dev/python3-devel (only needed on linux)
* Install pip (should be installed along with python3, if not follow instructions here: https://pip.pypa.io/en/stable/installation/)
* Install rxncon with `python -m pip install rxncon`
    * There is a known issue with installation of PyEDA, a library rxncon depends on, on Windows. See [[FAQ and possible errors]] for instructions on how to resolve this.
* Install openpyxl with `python -m pip install openpyxl`

## Installing the kboolnet R package
### Installing system build dependencies
#### Windows
* Install R version 4.0 or above (https://cran.r-project.org/)
* Install Rtools (https://cran.r-project.org/bin/windows/Rtools/)

#### Linux
* Install R version 4.0 or above (https://cran.r-project.org/)
    * NOTE: Both the `R-base-core` and `R-base-dev` packages are required. Naming for these packages is inconsistent across distributions, see below for a limited list:
        * on Ubuntu (22.04): `sudo apt install r-base-core r-base-dev`
        * on Fedora 37: `sudo dnf install R` (this installs `R-core`, `R-core-devel`, and other recommended packages)
        * on CentOS 7: `sudo yum install` ***TODO***
* Install system libraries: `libssl`, `libcurl4`, and `libxml2`
    * NOTE: THIS IS NOT AN EXHAUSTIVE LIST. Installation of the `devtools` R package in the next step may still fail. If it does, carefully read the output of `install.packages("devtools")`, identify which libraries are missing, and install them.
    * on Ubuntu: `sudo apt install libssl-dev libcurl4-openssl-dev libxml2-dev`
    * on Fedora: `sudo dnf install openssl-devel libcurl-devel libxml2-devel`

#### MacOS
* Install R version 4.0 or above (https://cran.r-project.org/)
* Install Xcode from the App Store or by running `xcode-select --install`

### Installing R build dependencies
* Install `devtools` R package by running `install.packages('devtools')` in an R shell
* Install `BiocManager` R package by running the following in an R shell:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("remotes")
```

### Installing kboolnet itself
Once all build dependencies are installed, the kboolnet R package can be installed using either `BiocManager::install()` or by manually building the package from source. The `BiocManager` method is highly recommended for most users; manually building from source is only necessary during package development.

#### `BiocManager` method
* Install kboolnet by running `BiocManager::install("Kufalab-UCSD/kboolnet")` in an R shell 

#### Manually build from source
* Install R dependencies with `BiocManager::install(c("numbers", "BoolNet", "googledrive", "tidyr", "dplyr", "ggplot2", "egg", "openxlsx", "optparse", "igraph", "RCy3", "rappdirs"))`
* Clone/otherwise download the repository from https://github.com/Kufalab-UCSD/kboolnet
* Build the package and install it. This can be done via command line, but we recommend using Rstudio.
    * Install Rstudio (https://posit.co/products/open-source/rstudio/)
    * Start Rstudio
    * Create a new project in the kboolnet directory 
    * In the menu bar, click Build -> Install & Restart

### Optional: install BioNetGen
To allow for BioNetGen rule-based reaction modeling, install BioNetGen 2.5.2 by downloading and extracting the appropriate archive from https://github.com/RuleWorld/bionetgen/releases/tag/BioNetGen-2.5.2

## Set up kboolnet package
* Run `library(kboolnet)` in an interactive R shell
* Run `setupKboolnet()` in an R shell and follow the prompts


# Docker container installation

***TODO***

