Welcome to the leo.sc wiki!

The leo.sc require quite a lot packages of dependancy, some of which might be difficult to install all together. In this case, it is wise to pre-install these packages.

* Augur: https://github.com/neurorestore/Augur
```{R}
devtools::install_github("Bioconductor/MatrixGenerics")
devtools::install_github("const-ae/sparseMatrixStats")
devtools::install_github("neurorestore/Augur")
```
* DoubletFinder: https://github.com/chris-mcginnis-ucsf/DoubletFinder
```{R}
remotes::install_github('chris-mcginnis-ucsf/DoubletFinder', force = TRUE)
```