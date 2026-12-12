## SATVILab compatibility build for R 4.6

This branch contains **COMPASS 1.52.0.9001**, a downstream build of
[Bioconductor 3.24 COMPASS 1.52.0](https://github.com/bioc/COMPASS/tree/1388cc47b34e88176aa47689c9bd8997b37b1ea1).
It applies [RGLab/COMPASS#86](https://github.com/RGLab/COMPASS/pull/86)
to replace two removed C interfaces in data reshaping. The model is unchanged.
Keep historical analyses pinned to their original package sources and versions.

COMPASS is by Lynn Lin, Kevin Ushey and Greg Finak, with contributions
from Raivo Kolde. The original copyright notices and Artistic License 2.0
apply. Please cite [the COMPASS paper](https://doi.org/10.1038/nbt.3187).
The upstream installation instructions follow.

[![action](https://github.com/RGLab/COMPASS/workflows/build/badge.svg)
[![codecov](https://codecov.io/gh/RGLab/COMPASS/branch/trunk/graph/badge.svg)](https://codecov.io/gh/RGLab/COMPASS)

COMPASS
=======

Combinatorial Polyfunctionality Analysis of Single Cells

`COMPASS` is now available on 
[Bioconductor](http://www.bioconductor.org/packages/devel/bioc/html/COMPASS.html)!

Getting Started
---------------

Install the release version of `COMPASS` with:

    library(BiocManager)
    BiocManager::install("COMPASS")

or the development version with:

    library(BiocManager)
    BiocManager::install(version = "devel")
    BiocManager::install("COMPASS")

To get an idea of how to use `COMPASS`, read 
[the vignette](http://www.bioconductor.org/packages/devel/bioc/vignettes/COMPASS/inst/doc/COMPASS.html).
