_How do I average a dataset of morphometric data (shape data) by group?_

For example, I want to get species mean shape data for a phylogenetically informed analysis.

Lets start with the input objects. We have a 3D array of n specimens shape data called `data`, and a factor grouping variable `group`, with m levels. We want to average the morphometric data by these m levels.

[Here you should familiarise yourself with the factor functions, such as `as.factor` and `levels`, see [here](http://stat.ethz.ch/R-manual/R-devel/library/base/html/factor.html) for more details].

The first thing to do is to change the 3D array data into a 2D matrix with geomorph function `two.d.array`
```{r eval = FALSE}
  x <- two.d.array(data)
```
The simplest way to approach this problem is to use the function `aggregate`, a function which computes summary statistics of data subsets:
```{r eval = FALSE}
means <- aggregate(x ~ group, FUN=mean)
```
However, note that it will append the group levels as the first column, but that can be fixed by
```{r eval = FALSE}
means <- (aggregate(x ~ group, FUN=mean))[,-1]
rownames(means) <- levels(group)
```
Now the resulting means object is a 2D array of group-means shape data, which can be reverted to a 3D array using `arrayspecs`

Why is `aggregate` good?   

1. You can use any function in FUN. e.g., FUN = mean, sd, var, etc. Even make a special one as a separate function, if you like.  
2. It can aggregate over multiple factors. For example,
```{r eval = FALSE}
means <- aggregate(x ~ A + B, FUN=mean)
```
will produce group means for all levels of B within all levels of A. This is the same as doing this:
```{r eval = FALSE}
group <- factor(paste(A, B))
means <- aggregate(x ~ group, FUN=mean)
```  

Remember, `aggregate` can be used on any 2D matrix or vector of data, e.g. centroid size, or other measurement data in your analyses.

--- Emma Sherratt & Mike Collyer