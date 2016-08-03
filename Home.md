![](https://github.com/geomorphR/geomorph/blob/gh-pages/images/geomorph.png)
# Welcome to the _geomorph_ wiki!

_geomorph_ is a freely available software package for geometric morphometric analyses of two- and three-dimensional landmark (shape) data in the *R* statistical computing environment. It can be installed from the Comprehensive *R* Archive Network, [CRAN](http://cran.r-project.org/web/packages/geomorph/).
Occasionally, we make updates here between uploads to CRAN; users can install via [GitHub](<https://github.com/geomorphR/geomorph>) the current beta version. Details on installation [here](https://github.com/geomorphR/geomorph/wiki/Installing-geomorph).  

_geomorph_ provides routines for all stages of a geometric morphometric analysis in two and three-dimensions. It allows one to read, manipulate, and digitize 2D and 3D landmark data, generate shape variables via Procrustes analysis for points, curves and surfaces, perform statistical analyses of shape variation and covariation, and provide graphical depictions of shapes and patterns of shape variation. _geomorph_  follows the data structures previously utilized in R in the 'shapes' package as well as in [J. Claude's book 'Morphometrics with R'](http://www.springer.com/us/book/9780387777894).

There are two important components of _geomorph_  that we emphasize. First, _geomorph_  allows GPA of both landmarks and semilandmarks for 2D and 3D data. As such, data from points, curves, and surfaces may be combined and used in a geometric morphometric shape analysis. Second, _geomorph_ allows digitization from 3D surface scans directly in R (one can also read in existing data). Thus, one may use the R environment for all stages of a geometric morphometric analysis.

# How to cite _geomorph_
When using _geomorph_ in publications, please cite the publication and software version. 

`Adams, D.C., and E. Otarola-Castillo. 2013. geomorph: an R package for the collection and analysis of geometric morphometric shape data. Methods in Ecology and Evolution. 4:393-399.`

and

`Adams, D.C., M. L. Collyer, A. Kaliontzopoulou, and E. Sherratt. 2016 geomorph: Software for geometric morphometric analyses. R package version 3.0.2 http://cran.r-project.org/web/packages/geomorph/index. html.`


# Some general features of the present version of _geomorph_:

## Shape Variable Generation
* GPA of landmarks (points) and semilandmarks (curve and surface points) using bending energy or Procrustes distance minimization.

## Statistical Analyses
* Analysis of Bilateral Symmetry (with calculation of symmetric and asymmetric shape components)
* Procrustes Anova/Regression
* Pairwise comparisons of groups
* Pairwise comparisons among slopes for groups as specified by a linear model
* Analysis of vectors and trajectories of phenotypic change
* Testing hypotheses of Modularity 
* Quantifying the degree of Morphological Integration (both PLS and RV approaches)
* Two-Block Partial Least Squares analysis
* Comparing Morphological Disparity among groups
* Phylogenetic Comparative Methods
* Assessment of phylogenetic signal (multivariate Kappa and tree length methods)
* Calculation of rate of trait evolution
* Assessment of degree of phylogenetic morphological covariation
* Phylogenetic ANOVA/regression for shape data

## Visualization
* GPA scatterplots
* Shape differences between specimens (deformation grids, landmark displacements)
* Plotting tangent space (principal components analysis)
* Allometry plots using several current approaches (CAC, regression scores, predicted regression lines)
* Plotting phenotypic trajectories
* Plotting phylogenies in tangent space
* 3D visualisation of shape deformations using TPS warping

## Data Collection
* read tps files
* read nts files
* read Morphologika files
* read ply files
* digitize landmarks and semilandmarks (points, curves, and surface landmarks) from 3D surface scans
* digitize landmarks on images

## Utilities
* easy conversion between 2D and 3D arrays
* estimate missing landmarks using either the Bending Energy approach and Regression approach
* registering landmarks on articulated structures
* writing data to tps files
* interactive functions for defining modular partitions and sliding semilandmarks
* interactive function for making links (wireframes) used in visualization of shape changes
* finding outliers

Over time we will incorporate additional routines in _geomorph_ to enhance its flexibility.

Contributors: [Dean Adams](http://www.public.iastate.edu/~dcadams/), [Mike Collyer](https://collyerlab.wordpress.com/), [Antigoni Kaliontzopoulou](http://antigonik.wixsite.com/akaliontzopoulou), and [Emma Sherratt](www.emmasherratt.com)
