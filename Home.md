# Intro
#### infercnvApp

This is an R shiny app created as a user friendly way to run the R package infercnv. **Infercnv** is used to explore tumor single cell RNA-Seq data to identify evidence for somatic large-scale chromosomal copy number alterations, such as gains or deletions of entire chromosomes or large segments of chromosomes. More information on infercnv can be found on the infercnv [Github Page](https://github.com/broadinstitute/infercnv/wiki).

# Outline
- [Intro](#intro)
- [Installing](#installing)
- [Running](#running)

# Installing

### Installing within R 
InfercnvApp can be installed within R using **devtools**. You can use the following commands from within R to do so: 
```
library("devtools")
devtools::install_github("broadinstitute/infercnvApp")
```
### GitHub source installation 
Alternaticvly, the infercnvApp package repository can be cloned from GitHub and installed like so:
```
git clone https://github.com/broadinstitute/infercnvApp.git
cd infercnvApp
R
> install.packages("./", repos=NULL, type="source")
```

# Running

