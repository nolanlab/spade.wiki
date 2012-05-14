The vignette distributed with the `spade` package provides a example with synthetic data that is useful in getting started with CytoSPADE. We recommend that new users start with that example. When you are ready to try CytoSPADE with "real" data, this page offers larger examples using CyToF high-dimensional data.

## Bone Marrow Surface Panel

All code blocks beginning with `R>` are intended to be executed in your R session. These instructions assume you have successfully installed the `spade` package.

1. Download sample data [Bendall_et_al_Science_2011_Marrow_1_SurfacePanel_Live_CD44pos_Singlets.fcs](https://github.com/downloads/nolanlab/spade/Bendall_et_al_Science_2011_Marrow_1_SurfacePanel_Live_CD44pos_Singlets.fcs)
1. Build CytoSPADE trees using the driver function. Note this can take anywhere from 5 minutes to 30 minutes depending on the number of cores that you have, speed of your processor(s), etc. 

    This dataset, derived from [Bendall et al. Science 2011](http://reports.cytobank.org/1/v1), includes approximately 30 surface markers, and we will be using all of them in the clustering process. Additionally we have set a few other parameters, specifically the number of clusters and the number of events to keep after downsampling, to best capture our data. We typically want to over-cluster by several-fold so that we capture transitional populations. 

        R> markers <- c("Cd(110,111,112,114)","Cell_length","Dy(163.929)-Dual","Er(165.930)-Dual","Er(166.932)-Dual","Er(167.932)-Dual","Er(169.935)-Dual","Eu(150.919)-Dual","Eu(152.921)-Dual","Gd(155.922)-Dual","Gd(157.924)-Dual","Gd(159.927)-Dual","Ho(164.930)-Dual","In(114.903)-Dual","Ir(190.960)-Dual","La(138.906)-Dual","Lu(174.940)-Dual","Nd(141.907)-Dual","Nd(143.910)-Dual","Nd(144.912)-Dual","Nd(145.913)-Dual","Nd(147.916)-Dual","Nd(149.920)-Dual","Pr(140.907)-Dual","Sm(146.914)-Dual","Sm(151.919)-Dual","Sm(153.922)-Dual","Tb(158.925)-Dual","Tm(168.934)-Dual","Yb(170.936)-Dual","Yb(171.936)-Dual","Yb(173.938)-Dual","Yb(175.942)-Dual")
        R> SPADE.driver("Bendall_et_al_Science_2011_Marrow_1_SurfacePanel_Live_CD44pos_Singlets.fcs", out_dir="output", cluster_cols=markers, layout=igraph0:::layout.kamada.kawai, downsampling_samples=5000, k=200, clustering_samples=50000)

1. Generate PDFs of the SPADE trees annotated with the median intensity of the different surface markers

        R> layout <- read.table(file.path("output","layout.table"))
        R> mst <- read.graph(file.path("output","mst.gml"),format="gml")
        R> SPADE.plot.trees(mst,"output",file_pattern="*fcs*Rsave",layout=as.matrix(layout),out_dir=file.path("output","pdf"),size_scale_factor=1.2)

    The resulting pdfs will be in the `output/pdf` directory; one for every parameter in the FCS file. They are labeled with the reporter isotope. 
