Well-organised morphometricians will have a consistent naming system for their specimens, such that information about the species and ID are included in the image name, and perhaps other information such as locality, sex, side (for asymmetry studies), replicate etc. (this in fact is recommended for new users of morphometrics. See [this blog post](http://www.emmasherratt.com/morphometrics/-goal-gathering-two-dimensional-landmark-coordinates-to-describe-the-shape-of-my-favourite-structure) for more details on starting up your morphometrics study). Although beware that the maximum length of path names for files on Windows machines is 260 characters.

E.g.,

`A_species_12345_F_Australia.jpg`

Here, the name of the specimen is the binomial species name, followed by it's specimen ID (maybe museum ID), the sex of the specimen and then the locality.

### Here is a simply workflow for converting this information into a table so that these classifiers can be used in geomorph functions.

Assuming you have a 3D array of the coordinate data, mydata, as read in using readland.tps(), readland.nts() or any other reasonable way.

```{r eval=F}
categories <- strsplit(dimnames(mydata)[[3]], "_")  
# separates the specimen names by underscore
```

`strspilt` is a very useful base function! If you are using a space, or period, just replace the second option with " " or ".". However it's very good practise to use underscores since spaces can cause REALLY irritating issues (particularly with `read.nexus` and other phylogeny reading functions)

In full, to use:
```{r eval=F}
# unlist into matrix format
classifiers <- matrix(unlist(categories), ncol=5, byrow=T) 
# add the specimen ID to the first column of the table 
classifiers <- cbind(dimnames(mydata)[[3]], classifiers) 
# rename the column headings
colnames(classifiers) <- c("fileID", "Genus", "Species", "ID", "Sex", "Locality")
# converts to data frame so can index using $
classifiers <- as.data.frame(classifiers)   
```

Simple! 

--- Emma Sherratt