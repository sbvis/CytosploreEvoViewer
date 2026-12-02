# Cytosplore EvoViewer

<img width="1920" height="1122" alt="EvoViewerTitle" src="images/EvoViewerTitle.png" />


## Overview

Cytosplore EvoViewer supports comparative analysis of single-cell transcriptomics across species, helping researchers explore marker-gene patterns and relate them to evolutionary context.

<img width="1405" height="928" alt="EvoViewerWorkflow" src="images/EvoViewerWorkflow.png" />

_Phylogeny-based interactive exploration of cell type attributes across twenty-five mammalian species in EvoViewer. The interface enables the identification of cell-type-specific markers and the evaluation of attribute changes across twenty-five mammalian species. Users can explore a specific marker gene, such asRORB (a), within a selected cell-type context, such as L5 IT (b), to observe how marker properties are distributed across different species (c). The module facilitates the comparison of cell abundance and other quantitative attributes (d) by mapping them directly onto the branches of a phylogenetic tree (e). Interactive controls support rapid switching between cell types (f) to perform targeted cell-type-specific analysis across the taxonomy (g)._

## Repositories

EvoViewer combines project-specific components with shared ManiVault components.

### Components developed for Cytosplore EvoViewer

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [XSCGeneDetectPlugin](https://github.com/ManiVaultStudio/XSCGeneDetectPlugin.git) | Marker-gene identification and gene table view. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCGeneDetectPlugin&columns=6)](https://github.com/ManiVaultStudio/XSCGeneDetectPlugin/graphs/contributors) |
| [XSCPhyTVuPlugin](https://github.com/ManiVaultStudio/XSCPhyTVuPlugin.git) | Phylogenetic tree view. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCPhyTVuPlugin&columns=6)](https://github.com/ManiVaultStudio/XSCPhyTVuPlugin/graphs/contributors) |
| [XSCClusterRankPlugin](https://github.com/ManiVaultStudio/XSCClusterRankPlugin.git) | Cluster hierarchy view and dataset subsampling. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCClusterRankPlugin&columns=6)](https://github.com/ManiVaultStudio/XSCClusterRankPlugin/graphs/contributors) |
| [XSCLoaderPlugin](https://github.com/ManiVaultStudio/XSCLoaderPlugin.git) | Loader for EvoViewer tree and metadata datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCLoaderPlugin&columns=6)](https://github.com/ManiVaultStudio/XSCLoaderPlugin/graphs/contributors) |
| [XSCTreeData](https://github.com/ManiVaultStudio/XSCTreeData.git) | EvoViewer tree data structure. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCTreeData&columns=6)](https://github.com/ManiVaultStudio/XSCTreeData/graphs/contributors) |
| [XSCTreeMetaData](https://github.com/ManiVaultStudio/XSCTreeMetaData.git) | EvoViewer species-trait metadata data structure. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/XSCTreeMetaData&columns=6)](https://github.com/ManiVaultStudio/XSCTreeMetaData/graphs/contributors) |
| [EvoViewerSetupPlugin](https://github.com/ManiVaultStudio/EvoViewerSetupPlugin.git) | Sets up the EvoViewer workspace and workflow. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/EvoViewerSetupPlugin&columns=6)](https://github.com/ManiVaultStudio/EvoViewerSetupPlugin/graphs/contributors) |

### Reused ManiVault components

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [ManiVault Core](https://github.com/ManiVaultStudio/core.git) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot.git) | Provides scatterplot visualization for point datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |

## Installers

Installer executable is available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

## Publications

<img width="1920" height="1122" alt="image" src="https://github.com/user-attachments/assets/64dd05a5-1949-4ad5-b0ce-bbc593ef1791" />

**April 2025 · IEEE PacificVis · Full Paper**

### [Cytosplore EvoViewer: Visual Analytics of Conserved Evolutionary Patterns in multi-species single-cell sequencing data](https://ieeexplore.ieee.org/document/11021027)

## Development resources

EvoViewer is assembled from separate ManiVault views, a dataset loader, and custom tree and species-metadata data types. The tutorial explains the analysis workflow; the component guides describe how to build and install those pieces and how their data fits together. These resources are useful when setting up a development workspace, preparing compatible input data, or changing one of the linked views.

- [EvoViewer tutorial](https://www.manivault.studio/tutorials/cytosplore-evoviewer): guided analysis workflow.
- [ManiVault Core](https://github.com/ManiVaultStudio/core#readme): application framework and development setup.
- [XSCLoaderPlugin](https://github.com/ManiVaultStudio/XSCLoaderPlugin#readme): supported input formats and example data.
- [XSCGeneDetectPlugin](https://github.com/ManiVaultStudio/XSCGeneDetectPlugin#readme): marker-gene analysis and linked outputs.
- [XSCPhyTVuPlugin](https://github.com/ManiVaultStudio/XSCPhyTVuPlugin#readme): phylogenetic tree visualization and metadata.
- [XSCClusterRankPlugin](https://github.com/ManiVaultStudio/XSCClusterRankPlugin#readme): gene hierarchy and cluster ranking workflow.
- [XSCTreeData](https://github.com/ManiVaultStudio/XSCTreeData#readme) and [XSCTreeMetaData](https://github.com/ManiVaultStudio/XSCTreeMetaData#readme): tree and species-metadata data types.

