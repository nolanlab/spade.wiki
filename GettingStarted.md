SPADE is a multi-platform R package. It takes in FCS files and settings, and outputs graph files (GML), PDFs of the graphs and FCS files with the "cluster" column appended.

We no longer support the Cytoscape GUI. An interactive viewer is available from www.cytobank.org. The PDF files can be edited (e.g. graphs can be rearranged) with software such as Adobe Illustrator. For more complex usages, many languages are able to read GML files, including R, Mathematica and Python.

We no longer support distribution via CRAN or Bioconductor. The instructions below install directly from Github and will ensure you have the latest release.

## Install
1. If you do not have version 3.0 or later of [R](http://www.r-project.org/), install it ([OSX](http://cran.rstudio.com/bin/macosx/), [Windows](http://cran.rstudio.com/bin/windows/), [Linux](http://cran.rstudio.com/bin/linux/)). Unless you have a compelling reason to do otherwise, we suggest the 64-bit version of R. 

1. Install the devtools and SPADE packages:

    R> install.packages("devtools")
    R> library(devtools)
    R> devtools::install_github("nolanlab/spade")

1. Test the installation by typing at the R prompt:

        library(spade)

    You should see output like the following:

        >library('spade')
        Loading required package: igraph
        Loading required package: Rclusterpp
        Loading required package: Rcpp
        Loading required package: RcppEigen

## Usage
Edit the file R/inst/runSPADE.R to setup your analysis, then run the file. For additional documentation about the R package, you can view the package vignette with `vignette("SPADE")` at the R prompt. Additionally all of the functions in the SPADE R package are documented; view their manual pages with `?<function>`, e.g., `?SPADE.driver`, at the R prompt.