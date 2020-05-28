&nbsp;
<h1 align="center">infercnvApp</h1>
&nbsp;&nbsp;

# Intro
#### infercnvApp

This is an R shiny app created as a user friendly way to run the R package infercnv. **Infercnv** is used to explore tumor single cell RNA-Seq data to identify evidence for somatic large-scale chromosomal copy number alterations, such as gains or deletions of entire chromosomes or large segments of chromosomes. More information on infercnv can be found on the infercnv [Github Page](https://github.com/broadinstitute/infercnv/wiki){:style="float}.


# Outline
- [Intro](#intro)
- [Installing](#installing)
- [Running](#running)
- [Structure](#structure)

&nbsp;

# Installing

### Installing within R 
InfercnvApp can be installed within R using **devtools**. You can use the following commands from within R to do so: 
```R
library("devtools")
devtools::install_github("broadinstitute/infercnvApp")
```
### GitHub source installation 
Alternatively, the infercnvApp package repository can be cloned from GitHub and installed like so:
```bash
git clone https://github.com/broadinstitute/infercnvApp.git
cd infercnvApp
R
> install.packages("./", repos=NULL, type="source")
```
&nbsp;

# Running
In order to start the shiny app, the following function needs to be ran in R: 
```R 
infercnvApp::infercnvApp()
``` 
The app will then open in a browser and look like so: 

<p align="center">
    <img width="90%" hight="90%" src="images/HomePage.png" />
</p>

 
&nbsp

# Structure

At the top of the app, there are the following three tabs:
<p align="center">
    <img width="90%" hight="90%" src="images/HomePage-mainTabsSmall.png" />
</p>
