_How do I delete specimens or landmarks from a dataset of morphometric data (shape data)?_

In this wiki, we will learn some simple ways to index 3D arrays of shape data. Recall that a 3D array is akin to having a p landmarks by k dimension matrix for each individual specimen arranged on separate filing cards, and these are stacked up into n dimensions, e.g.
![](https://github.com/geomorphR/geomorph/raw/gh-pages/images/2D%203D%20array.png)
A = 2D array (matrix); B = 3D array

How to check:
```{r eval = FALSE}
class(mydata)
[1] array
dim(mydata)
[1] 12 2 40 # This means there are 12 landmarks, in 2 dimensions, and 40 specimens.
```


You can read more about indexing of vectors and 2D arrays (matrices) [here, section 3.4](http://cran.r-project.org/doc/manuals/r-release/R-lang.html#Indexing).

R has a wonderful built in functionality to access parts of these arrays. This is why we don't write functions in _geomorph_ to add/delete specimens, or landmarks, because R has it already! 

## Indexing as it applies to *deleting specimens*. 
Say specimen 7 is an outlier, too juvenile perhaps, or damaged.
```{r eval = FALSE}
mydata.new <- mydata[,,-7]
```
Or if you know specimens 7 through to 10 are no good to use:
```{r eval = FALSE}
mydata.new <- mydata[,,-(7:10)]
```
For several specimens, or those out of sequence:
```{r eval = FALSE}
omit <- c(5,7, 11, 30) # make a vector of the specimen numbers to delete
mydata.new <- mydata[,,-omit]
```

This same technique can be applied to landmarks.
## Indexing as it applies to *deleting landmarks*. 
```{r eval = FALSE}
mydata.new <- mydata[-5,,)] # this removes landmark 5 from each specimen
dim(mydata.new)
[1] 11  2 40
```
Getting adept with indexing is a valuable skill with R. Have fun deleting!

--- Emma Sherratt