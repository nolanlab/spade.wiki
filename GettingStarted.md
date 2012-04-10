CytoSPADE is distributed as a multi-platform R package. An interactive GUI is available as a plugin for the [Cytoscape](http://cytoscape.org) Network Visualization Platform.

## Prerequisites
1. Version 2.14.x of R for [Mac](http://cran.r-project.org/bin/macosx/old/R-2.14.2.pkg), [Windows](http://cran.r-project.org/bin/windows/base/old/2.14.2/R-2.14.2-win.exe), or [Linux](http://cran.r-project.org/bin/linux/)

    **Do not use R version 2.15**

    R is available for both 32-bit and 64-bit architectures. Unless you have a compelling reason to do otherwise, we would suggest the 64-bit version of R. Note that at present we only build SPADE binary packages for OSX for 64-bit architectures. Thus on OSX, unless you have the appropriate build tools installed, you should choose 64-bit R.

2. Version 2.8.2 of [Cytoscape](http://chianti.ucsd.edu/Cyto-2_8_2/)

## Install
### Install CytoSPADE R Package
1. Download the appropriate spade package for your system
    
    Source and binary R packages are available at [source listing](//github.com/nolanlab/spade/downloads). Select the appropriate package for your system:
    - _Linux:_ spade_VERSION.tar.gz (note this a source package, you will need g++ installed to build the package)
    - _OSX:_ spade_VERSION.tgz (binary package for OSX, no compiler needed)
    - _Windows:_ spade_VERSION.zip (binary package for Windows, no compiler needed)

1. Move the downloaded package file to your Desktop.  

1. **Windows**:  Rename the file to _spade.zip_

1. Install the R package dependencies via BioConductor. Open R and run the following commands:
    
        source("http://bioconductor.org/biocLite.R")
        biocLite(c("igraph","flowCore"))

    - If R asks, "Update all/some/none? [a/s/n]:", type **a** and press **Enter**

1. Set your working directory to the folder containing the SPADE package (i.e. your Desktop)
    - **Windows**:  File --> Change dir... (select your Desktop)
    - **Mac**:  Misc --> Change Working Directory... (select your Desktop)

1. Install the SPADE R package. **Mac users** can follow [this graphical tutorial](http://www.stanford.edu/~esimonds/SPADE_Mac_graphical_installation_instructions.pdf). Otherwise, in R, run *one* of the following commands:

        install.packages("/Path/to/downloaded/SPADE/file",repos=NULL)  # For OSX and Windows
        install.packages("/Path/to/downloaded/SPADE/file",repos=NULL,type="source")  # For Linux or to install from source
        
    Note, if you followed the instructions above and changed your working directory to the location where you downloaded the SPADE file, the "/Path/to/downloaded/SPADE/file" will just be "./", e.g., "./spade_0.3.3.tgz" on OSX.

1. Test the installation by typing at the R prompt:

        library(spade)

    You should see output like the following (ignore the Warning message):

        > library(spade)
        Loading required package: igraph
        Scalable Robust Estimators with High Breakdown Point (version 1.3-01)
        Warning message:
        replacing previous import '.__C__character' when loading 'methods'

### Install the CytoSPADE Cytoscape plugin
1. Install [Cytoscape](http://www.cytoscape.org/download.html) (Installers available for all platforms)
1. Once Cytoscape, R and the SPADE R-package are installed, open R and run the following commands:

        library(spade)
        SPADE.installPlugin("/Applications/Cytoscape_v2.8.2")

    Change `/Applications/Cytoscape_v2.8.2` in the example above to the path to your Cytoscape installation. On OS X, it is typically in `/Applications/Cytoscape_v2.8.2`.

    You should see output like the following:

        > Successfully installed CytoSPADE plugin in: /Applications/Cytoscape_v2.8.2/plugins

## Usage
Open Cytoscape and select *Plugins -> SPADE* to begin using the Cytoscape plugin. For additional documentation about the R package, you can view the package vignette with `vignette("SPADE")` at the R prompt. Additionally all of the functions in the SPADE R package are documented; view their manual pages with `?<function>`, e.g., `?SPADE.driver`, at the R prompt.