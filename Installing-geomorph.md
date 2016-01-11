# Getting Started: Installing *geomorph*
These instructions assume you already have *R* (and perhaps also RStudio) installed. See <https://www.r-project.org/>

In R, to install *geomorph*.
```{r eval=FALSE}
install.packages("geomorph", dependencies = TRUE)
```
This will install the latest version of *geomorph* from CRAN <https://cran.rstudio.com/>.  
Alternatively, if you prefer menus:  
**Rapp**: Packages & Data >  Package Installer >  Choose CRAN (binaries) from drop down menu, type *geomorph* in box and click get list. Select *geomorph*, select install dependencies box, and click install selected.  
or  
**Rstudio**: Packages tab > Install: Install from CRAN repository >  type *geomorph* in box and select install dependencies box, and click install.  

Currently Snow Leopard (Mac OS 10.6) users are limited to *geomorph* v.2.1.2 via CRAN. Please download the tarball and install by source as described below.

## Installing from source
To install the *geomorph* package from package source, you can either download from GitHub or from CRAN. Either way, you must have compilers installed (see below for details).

To install the source package from GitHub:
```{r eval=FALSE}
install.packages("devtools", dependencies = TRUE)
devtools::install_github("EmSherratt/geomorph",ref = "master")
```

To install the source package from CRAN:
Download from CRAN <https://cran.rstudio.com/> the Package Source (.tar.gz file, a.k.a. tarball). Type in the console replace path with the path to file in " ", e.g.: 
```{r eval=FALSE}
install.packages("path/to/file/", repos = NULL, type = "source")
```

Alternatively via menus:  
**Rapp**: Packages & Data >  Package Installer >  Choose Local Source Package from drop down menu, click install, and browse directory for .tar.gz file then click open.  
or  
**Rstudio**: Packages tab > Install: Install from Package Archive File >  browse directory for .tar.gz file and click install.  

### Installing the stable current version
CRAN restricts the number of updates package maintainers can make in a year. Occasionally, bugs slip through that need to be fixed immediately. We maintain a "stable" version of the current CRAN version of *geomorph* in our GitHub repository:

To install the stable *geomorph* package:
```{r eval=FALSE}
devtools::install_github("EmSherratt/geomorph",ref = "Stable")
```

### Installing the beta version
We have a beta version for the upcoming version that contains the most current updates and new features. It is held on a GitHub repository:

To install the beta *geomorph* package:
```{r eval=FALSE}
devtools::install_github("EmSherratt/geomorph",ref = "Develop")
```

## Installing Compilers
#### Compilers for Mac users:
1)	Go to the Mac App store and download Xcode Development Tools <https://itunes.apple.com/au/app/xcode/id497799835?mt=12> and follow install instructions.
For OS10.6, follow the instructions here <http://kitcambridge.tumblr.com/post/17778742499/installing-the-xcode-command-line-tools-on-snow>.

2)	Download the compilers. For OS10.8 and below: go to CRAN website here and download the GNU Fortran compiler (gfortran-4.2.3.pkg) and follow install instructions. For OS10.9 and above: Open Terminal (Applications/Utilities) and type in:

> curl -O http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2

This will download the installer. Then type

> sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C /

This will install the compilers into the /usr/local/lib/ folder. The command sudo will ask for your password. Type it in, but note it will not appear on the line. Press return. The terminal window will fill with all the files being written. (This information is thanks to the The Coatless Professor <http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2 sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C />).

3)	Download and install XQuartz (X11) <http://xquartz.macosforge.org/trac> if it is not already on your Mac. It will be installed in the Utilities folder. This program must be running every time you use *geomorph* (required by rgl).

This is a short version of information available here <http://cran.r-project.org/bin/macosx/tools/> and here <http://r.research.att.com/tools/>. 

#### Compilers for Windows users:
Go to the *R* website and download RTools <http://cran.rstudio.com/bin/windows/Rtools>. Make sure to download the correct version!
Follow the install instructions.
You may need to modify the path (asked during the installing). Try first without ticking the box on the install window. If running `install_github()` above does not work then reinstall the RTools with the new path box ticked). Alternatively, use the function `find_rtools()` in devtools package.

For more information for Windows users, see here <http://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset>.

### Using *geomorph*
Regardless of how you install *geomorph*, in order to use it you must start every session by loading the package
```{r}
library(geomorph)
```
You'll notice that a black warning message is printed in the console saying the package rgl and ape are also loaded. All of the 3D plots of interactive functions of *geomorph* are run through rgl <https://cran.r-project.org/web/packages/rgl/index.html>. ape is called for several phylogenetic analyses.
