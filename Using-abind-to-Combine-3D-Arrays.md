Many users of geomorph may not be aware of the R package _abind_; a useful package to have installed because the function `abind` allows users to easily concatenate their 3D arrays of shape variables for analysis. Below I shall demonstrate its functionality.

## Using abind to Combine 3D Arrays of Shape Variables

The 3D array object format is integral to storing shape variables for analysis with _geomorph_ and other R packages designed for geometric morphometric data. As a quick reminder, here is the difference between a 2D and 3D array:

![](https://github.com/geomorphR/geomorph/blob/gh-pages/images/2D%203D%20array.png)

A 3D array has 3 dimensions. To access elements:
`A[ row , column , sheet ]`
or
`A[p,k,n] # where p=landmarks, k=dimensions, n=specimens` 

The geomorph function `arrayspecs` is used to convert a 2D array into a 3D array

The package _abind_, available on CRAN, has the function `abind` which is perfect for our needs. It is like using `rbind` and `cbind` on 2D arrays. Below I give 2 likely scenarios and example code:

## Combine two datasets of shape coordinates that have the same number of landmarks and same dimensions. 
For example, combine data from two TPS files, each read in using `readland.tps`

```{r eval=FALSE}
> dim(array1)
[1] 12  2 10

> dim(array2)
[1] 12  2 13

> newarray <- abind(array1, array2, along=3) # along =3 refers to the dimension

> dim(newarray)
[1] 12  2 23
```

## Combine two datasets of shape coordinates that have the same dimensions and same specimens. 
For example, combine data taken on the same specimens at different times, such as using `digitize2d` once, and adding landmarks later on after realising more data is needed. [This assumes the specimen order is the same on both arrays]

```{r eval=FALSE}
> dim(array1)
[1] 12  2 20

> dim(array2)
[1] 5  2 20

> newarray <- abind(array1, array2, along=1)

> dim(newarray)
[1] 17  2 20
```

Of course, you are not limited to combining just 2 3D arrays here. You can combine as many as you wish.

_Remember that you should only be combining raw, pre-Procrustes superimposed landmark data_.

And in case you don't know this little trick: it is not necessary to import the whole abind library in your script (e.g. library(abind)). Once abind is installed in your R folder, you can use the function simply by typing:

`abind::abind()`

Easy! 

---Emma

