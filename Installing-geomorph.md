# Getting Started: Installing *geomorph*
These instructions assume you already have *R* (and perhaps also RStudio) installed. See <https://www.r-project.org/> "Download and Install R". For Mac users, please also install [XQuartz](https://www.xquartz.org/). If you are using Linux, please make sure to install dependencies of the [rgl](https://launchpad.net/ubuntu/xenial/+source/rgl) package first.

In R, to install *geomorph*:
```{r eval=FALSE}
install.packages("geomorph", dependencies = TRUE)
```
This will install the latest version of *geomorph* from CRAN <https://cran.rstudio.com/>.  
Alternatively, if you prefer menus:  
**Rapp**: Packages & Data >  Package Installer >  Choose CRAN (binaries) from drop down menu, type *geomorph* in box and click get list. Select *geomorph*, select install dependencies box, and click install selected.  
or  
**Rstudio**: Packages tab > Install: Install from CRAN repository >  type *geomorph* in box and select install dependencies box, and click install.  

## Installing from source
To install the *geomorph* package from source, as a .tar.gz file downloaded from GitHub or from CRAN:

To install the source package from GitHub:
```{r eval=FALSE}
install.packages("devtools", dependencies = TRUE)
devtools::install_github("geomorphR/geomorph",ref = "Stable")
```
We recommend that users install geomorph from our "Stable" branch on the GitHub repository, which we keep fully up to date with bug fixes known in the current version on CRAN (because CRAN restricts the number of updates package maintainers can make in a year).

To install the source package from CRAN:
Download from CRAN <https://cran.rstudio.com/> the Package Source (.tar.gz file, a.k.a. tarball). Type in the console replace path with the path to file in " ", e.g.: 
```{r eval=FALSE}
install.packages("path/to/file/", repos = NULL, type = "source")
```

Alternatively via menus:  
**Rapp**: Packages & Data >  Package Installer >  Choose Local Source Package from drop down menu, click install, and browse directory for .tar.gz file then click open.  
or  
**Rstudio**: Packages tab > Install: Install from Package Archive File >  browse directory for .tar.gz file and click install.  

### Installing the beta version
We have a beta version for the upcoming version that contains the most current updates and new features. It is held on a GitHub repository:

To install the beta *geomorph* package:
```{r eval=FALSE}
devtools::install_github("geomorphR/geomorph",ref = "Develop")
```

### Using *geomorph*
Regardless of how you install *geomorph*, in order to use it you must start every session by loading the package
```{r}
library(geomorph)
```
You'll notice that a black warning message is printed in the console saying the package rgl and ape are also loaded. All of the 3D plots of interactive functions of *geomorph* are run through rgl <https://cran.r-project.org/web/packages/rgl/index.html>. ape is called for several phylogenetic analyses.
