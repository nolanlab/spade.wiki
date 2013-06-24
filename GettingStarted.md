CytoSPADE is distributed as a multi-platform R package. An interactive GUI is available as a plugin for the [Cytoscape](http://cytoscape.org) Network Visualization Platform.

## Prerequisites
1. Version 2.15.x of [R](http://www.r-project.org/) for your platform:
    [OSX](http://cran.rstudio.com/bin/macosx/old/R-2.15.1-signed.pkg)
    [Windows](http://cran.r-project.org/bin/windows/base/old/2.15.3/R-2.15.3-win.exe)
    [Linux](http://cran.rstudio.com/bin/linux/)
    <b>SPADE is not yet compatible with R 3.x.</b>

    R is available for both 32-bit and 64-bit architectures. Unless you have a compelling reason to do otherwise, we would suggest the 64-bit version of R. 

2. Version 2.8.2 of [Cytoscape](http://chianti.ucsd.edu/Cyto-2_8_2/)

    Note:  On OS X Mountain Lion, you may see a message "Cytoscape is damaged and cannot be opened".  This is due to the Gatekeeper feature which limits installation to authorized developers.  Instructions to temporarily bypass Gatekeeper can be found [here](http://its.uiowa.edu/apps2/support/article/4038)

   
## Install
### Install CytoSPADE R Package
1. Install the *SPADE* R package from Bioconductor

    Both the source and binary packages are available from Bioconductor. *SPADE* is updated fairly frequently, so at present, we suggest you install directly from the current development release of Bioconductor (2.11).

        install.packages("spade", repos=c("http://cran.fhcrc.org/","http://bioconductor.org/packages/2.11/bioc"))

    The switch to Bioconductor is recent, so please file an issue if you run into problems.

1. Test the installation by typing at the R prompt:

        library(spade)

    You should see output like the following:

        > library(spade)
        Loading required package: igraph0
        Scalable Robust Estimators with High Breakdown Point (version 1.3-01)

### Install the CytoSPADE Cytoscape plugin
1. Install [Cytoscape](http://www.cytoscape.org/download.html) (Installers available for all platforms)
1. Once Cytoscape, R and the SPADE R-package are installed, open R and run the following commands:

        library(spade)
        SPADE.installPlugin("/Applications/Cytoscape_v2.8.2")

    Change `/Applications/Cytoscape_v2.8.2` in the example above to the path to your Cytoscape installation. On OS X, it is typically in `/Applications/Cytoscape_v2.8.2`. On Windows, it is typically `C:/Program Files/Cytoscape_v2.8.2`. Note: If you use Windows Vista or Windows 7, you need to right-click on R and select "Run as administrator" to be able to save the plugin to your Program Files directory.

    You should see output like the following:

        > Successfully installed CytoSPADE plugin in: /Applications/Cytoscape_v2.8.2/plugins

## Usage
Open Cytoscape and select *Plugins -> SPADE* to begin using the Cytoscape plugin. For additional documentation about the R package, you can view the package vignette with `vignette("SPADE")` at the R prompt. Additionally all of the functions in the SPADE R package are documented; view their manual pages with `?<function>`, e.g., `?SPADE.driver`, at the R prompt.