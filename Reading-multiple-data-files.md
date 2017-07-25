Our function to read in landmark data are limited to a single file input with a single 3D array returned (exception is readmulti.nts, but see [this post](https://github.com/geomorphR/geomorph/wiki/Reading-NTS-files) as to why).
But it is simple to read multiple files in and concatenate into a single 3D array using a simple `for` loop. For example:

`library(geomorph)`

`library(abind)`
abind is a great library to concatenate 3D arrays quickly and efficiently

First make a character vector of the file names

```{r eval = FALSE}
filelist <- list.files(pattern = ".dta")
```
here the file is a .dta file (NTS multiple specimen format)

You can also add `path=` option in here if you wish, else it lists the files from the working directory

Then simply, make an empty object that will be the 3D array of coordinate data

```{r eval = FALSE}
mydata <- NULL
```

And then loop over the file list

```{r eval = FALSE}
for(i in filelist){ mydata <- abind(mydata, readland.nts(i))}
```

The dimnames of mydata are the specimen labels listed within each file

Perhaps you want to know which file the data came from. Simply:


```{r eval = FALSE}
filelist <- list.files(pattern = ".dta")
mydata <- NULL
for(i in filelist){
  tmp <- readland.nts(i)
  mydata$coords <- abind(mydata$coords, tmp)
  mydata$names <- rbind(mydata$names,cbind(dimnames(tmp)[[3]], i))
  }
colnames(mydata$names) <- c("specimen", "file")
```

This will return mydata which is a list, containing `$coords` and `$names`, where `$coords` are the raw coordinate data, named by the specimen name inside the .dta file, and `$names` is a dataframe with the name of the specimens in first column and the name of the .dta file they came from in the second column.

These loops can be easily edited to work with `readland.tps` and `read.morphologika`

