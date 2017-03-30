Our function `plotTangentSpace` performs a Principal Components Analysis (PCA) of shape variation and plots two dimensions of tangent space for a set of Procrustes-aligned specimens with thin-plate spline (TPS) grids denoting the shape changes associated with the first PC. It is a wrapper for the R function `prcomp`, designed for shape data. When the function is assigned to an object, e.g. `PCA <- plotTangentSpace()`, a list is returned with the pc scores (`$pc.scores`) and the shape coordinates for the minima and maxima of each PC axis (`$pc.shapes`). Use `summary(PCA)` to get a table summarizing the percent variation explained by each pc axis (equivalent to summary of `prcomp`).

Here we explore a few options to do advance of plotting PCAs and TPS grids with geomorph and R base functions. 

## Plotting Principal Components Analysis Graphs with TPS grids.

Publications of geometric morphometric data usually have at least one figure showing the results of a PCA and accompanying shape changes for the plotted axes. For example:

![](https://github.com/geomorphR/geomorph/blob/gh-pages/geomorph%20user%20guide/PCA%20with%20shape%20change%20grids.png)

### To make this graph: Let's use the plethodon data example
``` {r eval = FALSE}
library(geomorph)
data(plethodon) 
Y.gpa <- gpagen(plethodon$land)    #GPA-alignment
```

We'll make a factor out of both the species and site classifiers, creating a factor with four levels:
``` {r eval = FALSE}
gp <- as.factor(paste(plethodon$species, plethodon$site))
 [1] Jord Symp  Jord Symp  Jord Symp  Jord Symp  Jord Symp  Jord Symp  Jord Symp  Jord Symp  Jord Symp 
[10] Jord Symp  Teyah Symp Teyah Symp Teyah Symp Teyah Symp Teyah Symp Teyah Symp Teyah Symp Teyah Symp
[19] Teyah Symp Teyah Symp Jord Allo  Jord Allo  Jord Allo  Jord Allo  Jord Allo  Jord Allo  Jord Allo 
[28] Jord Allo  Jord Allo  Jord Allo  Teyah Allo Teyah Allo Teyah Allo Teyah Allo Teyah Allo Teyah Allo
[37] Teyah Allo Teyah Allo Teyah Allo Teyah Allo
Levels: Jord Allo Jord Symp Teyah Allo Teyah Symp
```

Let's create a colour vector to colour the groups, e.g. using `rainbow`
``` {r eval = FALSE}
col.gp <- rainbow(length(levels(gp))) # generates a set of different colour over the rainbow spectrum
[1] "#FF0000FF" "#80FF00FF" "#00FFFFFF" "#8000FFFF"
```
You can also assign the names by hand using [Hex codes](http://www.color-hex.com/) or names of colours (e.g. "grey", "black"; a full list can be found [here](http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf)). 

This vector needs to have dimension labels
``` {r eval = FALSE}
names(col.gp) <- levels(gp)
```

Using `match` we can generates a vector of length(n) assigning a colour to each specimen:
``` {r eval = FALSE}
col.gp <- col.gp[match(gp, names(col.gp))]
  Jord Symp   Jord Symp   Jord Symp   Jord Symp   Jord Symp   Jord Symp   Jord Symp   Jord Symp 
"#80FF00FF" "#80FF00FF" "#80FF00FF" "#80FF00FF" "#80FF00FF" "#80FF00FF" "#80FF00FF" "#80FF00FF" 
  Jord Symp   Jord Symp  Teyah Symp  Teyah Symp  Teyah Symp  Teyah Symp  Teyah Symp  Teyah Symp 
"#80FF00FF" "#80FF00FF" "#8000FFFF" "#8000FFFF" "#8000FFFF" "#8000FFFF" "#8000FFFF" "#8000FFFF" 
 Teyah Symp  Teyah Symp  Teyah Symp  Teyah Symp   Jord Allo   Jord Allo   Jord Allo   Jord Allo 
"#8000FFFF" "#8000FFFF" "#8000FFFF" "#8000FFFF" "#FF0000FF" "#FF0000FF" "#FF0000FF" "#FF0000FF" 
  Jord Allo   Jord Allo   Jord Allo   Jord Allo   Jord Allo   Jord Allo  Teyah Allo  Teyah Allo 
"#FF0000FF" "#FF0000FF" "#FF0000FF" "#FF0000FF" "#FF0000FF" "#FF0000FF" "#00FFFFFF" "#00FFFFFF" 
 Teyah Allo  Teyah Allo  Teyah Allo  Teyah Allo  Teyah Allo  Teyah Allo  Teyah Allo  Teyah Allo 
"#00FFFFFF" "#00FFFFFF" "#00FFFFFF" "#00FFFFFF" "#00FFFFFF" "#00FFFFFF" "#00FFFFFF" "#00FFFFFF" 
```

run the `plotTangentSpace` function and save the results to PCA object
``` {r eval = FALSE}
PCA <- plotTangentSpace(Y.gpa$coords)
# PCA is a list containing the pc.summary
summary(PCA) # equivalent of PCA$pc.summary$importance
                              PC1        PC2        PC3        PC4        PC5        PC6        PC7
Standard deviation     0.04307484 0.03958025 0.02034959 0.01509451 0.01313772 0.01293281 0.01244592
Proportion of Variance 0.36743000 0.31023000 0.08201000 0.04512000 0.03418000 0.03312000 0.03068000
Cumulative Proportion  0.36743000 0.67767000 0.75967000 0.80479000 0.83897000 0.87209000 0.90277000
...
```
which can be used to make the new axis labels
``` {r eval = FALSE}
xlab <- paste("Principal Component 1 ", "(", round(PCA$pc.summary$importance[2,1]*100, 1), "%)", sep="")
xlab
[1] "Principal Component 1 (36.7%)"
ylab <- paste("Principal Component 2 ", "(", round(PCA$pc.summary$importance[2,2]*100, 1), "%)", sep="")
```

We will use the advanced plotting functions `layout` and `par` to build up this multipart figure
``` {r eval = FALSE}
mat <- matrix(c(4,5,0,1,1,2,1,1,3), 3)
     [,1] [,2] [,3]
[1,]    4    1    1
[2,]    5    1    1
[3,]    0    2    3
```

With this function, we have divided up the plotting window into a 3x3 grid, and the numbers correspond to the order and location of each item being plotted
``` {r eval = FALSE}
layout(mat, widths=c(1,1,1), heights=c(1,1,0.6))# set the size of the rows and columns
# Item 1 to plot, the graph of PC1 vs PC2
par(mar=c(4, 4, 1, 1)) # sets the margins
```

PCA also contains the pc scores in `PCA$pc.scores`. Here we take the first two columns for PC1 and PC2 and plot them"
``` {r eval = FALSE}
plot(PCA$pc.scores[,1], PCA$pc.scores[,2], pch=21, cex=2, bg=col.gp, xlab=xlab, ylab=ylab, asp=T)
legend(-0.09, 0.07, legend= unique(gp), pch=19,  col=unique(col.gp))
```
_*Very important*: when plotting PC axes, always show them on the same scale, i.e. asp=1._

Finally we add the TPS grids to demonstrate the shape changes along each axis. PCA contains the shape matrices PCA$pc.shapes.
``` {r eval = FALSE}
ref <- mshape(Y.gpa$coords)# assign mean shape for use with plotRefToTarget below

# Item 2 to plot, the first TPS grid; here we use the outline option to add to the visualisation
par(mar = c(0,0,0,0)) # sets the margins
plotRefToTarget(ref,PCA$pc.shapes$PC1min,outline=plethodon$outline)
# Item 3
plotRefToTarget(ref,PCA$pc.shapes$PC1max,outline=plethodon$outline)
# Item 4
plotRefToTarget(ref,PCA$pc.shapes$PC2max,outline=plethodon$outline)
# Item 5
plotRefToTarget(ref,PCA$pc.shapes$PC2min,outline=plethodon$outline)
```
Resources to learn more about plotting in R:  
https://stat.ethz.ch/R-manual/R-devel/library/graphics/html/plot.html  
http://seananderson.ca/courses/11-multipanel/multipanel.pdf  
http://www.statmethods.net/advgraphs/parameters.html  

## 3D shape change graphs
If you want to do the same as this example but your landmark data are 3D, then it is simply one more step.

First you must plot the PC minima and maxima graphs in the rgl window in R. Follow the steps on [this wiki page](https://github.com/geomorphR/geomorph/wiki/Automating-Saving-3D-Shape-Change-Graphs) to do that. Then use the `library(png)` function `readPNG`to read in the file, plot using `rasterImage`, as follows:

``` {r eval = FALSE}
tmp <- readPNG("PC1min.png") # read in png file
plot(c(0,dim(tmp)[2]),c(0,dim(tmp)[1]),type="n", axes=F, xlab = "", ylab = "",asp=T) # make empty plot
rasterImage(tmp,0,0,dim(tmp)[2],dim(tmp)[1]) # plot png file
```
This can be substituted into the code above to plot 2D screenshots of the 3D graphs onto the 2D tangent space.

--- Emma Sherratt