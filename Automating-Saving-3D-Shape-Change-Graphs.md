We will use some elegant R code to plot a 3D shape change graph, set its orientation in the rgl window, and save a screenshot to the working directory. Then we will look at a loop that allows you to automate this process for all of your graphs.

Here, I showed you how to use the R plotting layout functions to make a publication ready figure of a Principal Components Analysis plot and accompanying shape change graphs to describe the variation along each principal axis (PC). It was easy to do, because the data are 2D coordinates. 

But what if you have 3D coordinate data? The shape change graphs made with `plotRefToTarget` are plotted in the rgl window. Here I shall explain how you can save these plots, and save the position and orientation of the graph to use in every plot you make.

Let's use the scallop dataset in _geomorph_.

```{r eval = FALSE}
data(scallops)
Y.gpa <- gpagen(A=scallops$coorddata, curves=scallops$curvslide, 
surfaces=scallops$surfslide) # Procrustes superimposition
PCA <- plotTangentSpace(Y.gpa$coords)# PCA and save the results to an object
ref <- mshape(Y.gpa$coords) # get the mean shape
```

To aid visualisations of the scallop shell shape data, we will make a 'links' matrix, to link the outer landmarks together so we can see a nice scallop shell:

```{r eval = FALSE}
scallinks <- matrix(c(1,rep(2:16, each=2),1), nrow=16, byrow=TRUE)
scallinks
      [,1] [,2]
 [1,]    1    2
 [2,]    2    3
 [3,]    3    4
 [4,]    4    5
 [5,]    5    6
 [6,]    6    7
 [7,]    7    8
 [8,]    8    9
 [9,]    9   10
[10,]   10   11
[11,]   11   12
[12,]   12   13
[13,]   13   14
[14,]   14   15
[15,]   15   16
[16,]   16    1
```

So now, if we use the `plotRefToTarget` function to show the shape change from the mean along PC1 to the negative end:
```{r eval = FALSE}
plotRefToTarget(ref,PCA$pc.shapes$PC1min, gridPars=gridPar(tar.pt.bg = "blue", 
tar.link.col="blue", tar.link.lwd=2), method="points", links = scallinks, axes=F)
```
![](https://github.com/geomorphR/geomorph/blob/gh-pages/geomorph%20user%20guide/auto%203d%201.jpg)

Now you can just save a screenshot of this:
```{r eval = FALSE}
rgl.snapshot("PC1min_dorsal.png", fmt="png", top=TRUE)
```

However, in the image above, you'll notice that the scallop is wonky, and that's unappealing. Of course, you can manually reorient the scallop using the left mouse button and rotating it so it is aligned, like this:

![](https://github.com/geomorphR/geomorph/blob/gh-pages/geomorph%20user%20guide/auto%203d%202.jpg)

Here's the first BIG TIP of this post: once you've moved it into place, you can save this orientation as follows
```{r eval = FALSE}
usrMat.top <- par3d()$userMatrix # set by hand, adjust specimen into position
```

which looks like:

```{r eval = FALSE}
usrMat.top
          [,1]        [,2]        [,3]     [,4]
[1,]  0.936225653  0.35137615 0.004032379    0
[2,] -0.351306945  0.93565524 0.033651389    0
[3,]  0.008051344 -0.03292183 0.999425352    0
[4,]  0.000000000  0.00000000 0.000000000    1
```

To use this, simply run this line of code before using `plotRefToTarget`
`open3d(FOV=0, userMatrix = usrMat.top)`

Note that here I've also set the field of view, FOV, to 0, which is parallel projection, as opposed to the default 60, which is perspective projection (try plotting a cube to see how this changes what it looks like).

All together:
```{r eval = FALSE}
open3d(FOV=0, userMatrix = usrMat.top)
plotRefToTarget(ref,PCA$pc.shapes$PC1min,gridPars=gridPar(tar.pt.bg = "blue", 
tar.link.col="blue", tar.link.lwd=2), method="points", links = scallinks, axes=F)
rgl.snapshot("PC1min_dorsal.png", fmt="png", top=TRUE)
```

We can also change the size of the window to make the graphs higher resolution when they are saved by using
windowRect <- c(0,0,600,600) # sets size of window to 600 by 600 pixels
```{r eval = FALSE}
# to use:
open3d(FOV=0, userMatrix = usrMat.top, windowRect=windowRect)
```

The reason we save the orientation of the scallop is that we want it in the same orientation when we plot PC1max, and the PC2 plots also. Simply replace `PCA$pc.shapes$PC1min` for `PCA$pc.shapes$PC1max` in the code above and change the name of the image in `rgl.snapshot` and you can save all of your graphs in the same orientation!

BUT WAIT. It gets much better. Say you also want the side view of the scallop. Again, open a plot window, plot the graph and manually rotate the scallop to the side then save the `$userMatrix`

```{r eval = FALSE}
open3d(); view3d(fov=0);plot3d(PCA$pc.shapes$PC1min, type="s", asp=F) # open a mesh on rgl
```
![](https://github.com/geomorphR/geomorph/blob/gh-pages/geomorph%20user%20guide/auto%203d%203.jpg)

```{r eval = FALSE}
usrMat.side <- par3d()$userMatrix # set by hand, adjust specimen into position

usrMat.side
          [,1]        [,2]       [,3]    [,4]
[1,]  0.03007364 -0.03524868 0.99892581    0
[2,] -0.34105843  0.93903941 0.04340348    0
[3,] -0.93956089 -0.34199756 0.01621845    0
[4,]  0.00000000  0.00000000 0.00000000    1
```

Now you have two orientations saved of your scallop! You could easily substitute this matrix into the code before to save each PC min and max image at the different orientations. You'll already notice that it's getting repetitive... and that means automation time!

And we can put this into a simple loop to do it all for us:

```{r eval = FALSE}
views <- c("top", "side") # set a vector of the views
PCs <- c("PC1min", "PC1max", "PC2min", "PC2max") # a vector of the PCs
attach(PCA$pc.shapes) # so we can call each PC shape from this list
# start loop
for(i in PCs){
  for(j in views){
    open3d(FOV=0, userMatrix=as.name(paste("usrMat", j, sep=".")), windowRect=windowRect)
    plotRefToTarget(ref,get(i),gridPars=gridPar(tar.pt.bg = "blue", 
tar.link.col="blue", tar.link.lwd=2), method="points", links = scallinks, axes=F)
    filename <- paste("Wireframe_",i,"_",j,".png", sep="")
    rgl.snapshot(filename, fmt="png", top=TRUE)
    rgl.close() # closes the window!
  }} 
detach(PCA$pc.shapes)  # clean up environment
```

Now look in your working directory and you'll find 8 files.
![](https://github.com/geomorphR/geomorph/blob/gh-pages/geomorph%20user%20guide/auto%203d%204.jpg)

There is so much more you can do with this - the limits are your imagination! Have fun plotting!

--- Emma Sherratt

