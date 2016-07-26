One of the great new additions to _geomorph_ version 3.0 is the new utility function `geomorph.data.frame`. The output is a list similar to the R data frame to facilitate analysis of shape data in functions where covariates are required.


# geomorph.data.frame

This function produces a list (class: "`geomorph.data.frame`") that can be used like a data frame in the following analytical functions:

`advanced.procD.lm`, `bilat.symmetry`, `morphol.disparity`, `procD.allometry`, `procD.lm`, `procD.pgls`, and `trajectory.analysis`

Purpose: it is similar to the function, `data.frame`, but without the constraint that data must conform to an n (observations) x p (variables) matrix. Rather, the list produced is constrained only by n. List objects can be Procrustes residuals (coordinates) arrays, matrices, variables, distance matrices, and phylogenetic trees. 

Example usage:
Once all of the objects are coerced into a list using geomorph.data.frame(), they can simply be called by name in a function, alleviating all the long, complex object names with $

```{r eval=FALSE}
data(plethodon)  # The geomorph standard example dataset
Y.gpa <- gpagen(plethodon$land)    #GPA-alignment  
gdf <- geomorph.data.frame(shape = Y.gpa$coords, 
site = plethodon$site, species = plethodon$species) # make the geomorph data frame

procD.lm(shape ~ species * site, data = gdf, iter = 999, RRPP = FALSE)

Call:
procD.lm(f1 = shape ~ species * site, iter = 999, RRPP = FALSE,      data = gdf) 

Type I (Sequential) Sums of Squares and Cross-products
Randomization of Raw Values used
1000 Permutations

             Df       SS       MS     Rsq      F       Z Pr(>F)   
species       1 0.029258 0.029258 0.14856 14.544  4.9353  0.001 **
site          1 0.064375 0.064375 0.32688 32.000 10.2468  0.001 **
species:site  1 0.030885 0.030885 0.15682 15.352  5.0477  0.001 **
Residuals    36 0.072422 0.002012                                 
Total        39 0.196940                                          
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```

Benefits: this conforms with the way that many R functions operate; users that are used to working with data frames in similar R packages (such as packages ape, geiger, phytools) will find familiarity in this new implementation; and it results in overall much neater code!

Note: theses geomorph functions will still take variable inputs in the way of previous geomorph versions, e.g.,

```{r eval=FALSE}
data(plethodon)  # The geomorph standard example dataset
Y.gpa <- gpagen(plethodon$land)    #GPA-alignment  

procD.lm(Y.gpa$coords ~ plethodon$species * plethodon$site, iter = 999, RRPP = FALSE)
```
But be aware that if you are evaluating a model Y~1, then the geomorph dataframe must be used.