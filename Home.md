&nbsp;
<h1 align="center">infercnvApp</h1>
&nbsp;&nbsp;

# Intro
#### infercnvApp

This is an R shiny app created as a user friendly way to run the R package infercnv. **Infercnv** is used to explore tumor single cell RNA-Seq data to identify evidence for somatic large-scale chromosomal copy number alterations, such as gains or deletions of entire chromosomes or large segments of chromosomes. More information on infercnv can be found on the infercnv [Github Page](https://github.com/broadinstitute/infercnv/wiki)


# Outline
- [Intro](#intro)
- [Installing](#installing)
- [Running](#running)
    + [Structure](#structure)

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
Once the function is ran, the app will open in a browser and main page will appear like so: 

<p align="center">
    <img width="90%" hight="90%" src="images/HomePage.png" />
</p>

 

## Structure

At the top of the app, there are there tabs; **Home**, **Upload Files And Settings**, **Analysis Output**


### Home 

The **Home** tab provides information about running infercnv and about each step of the analysis process in several sub-tabs. 

<p align="center">
    <img width="90%" hight="90%" src="images/HomeTab.png" />
</p>

The **Running infercnv** tab includes insight into the many settings and options available in running infercnv, from the basic to the more advanced settings and options. 

**Infercnv Figures** has information on interpreting the figure that is output by the infercnv analysis. 

**Example Data** tab gives the final output when running infercnv using the provided example data. It also provides links to additional example data with the output figures for those as well.

**Citation** contains the citation information for infercnv, along with several other citations that were used for the creation of infercnv. 

**Session Info** shows the information about the current R session, providing information about R, the Operating System, and loaded or attached R packages. 


### Upload Files And Settings


**Upload Files And Settings** is where infercnv's 2-step protocol is preformed, the user can upload their data files and run infercnv. 

### Step1: Upload Files 
Here users can upload their **Raw Counts Matrix**, **Gene Order File**, and 









