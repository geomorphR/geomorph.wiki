When starting out in a geometric morphometrics study, the common questions are ones of repeatability and measurement error:

_How much of the variation in the Procrustes residuals is due to human (digitizing) error? How much is due to paralax (2D photographs)? How much is due to the threshold choice (3D surface meshes)?_

No one is perfect. And neither will our measurements be. But we can take a few precautions to minimise error.

In geometric morphometrics, error can come from many different stages in the data collection process. It is important to assess where in your study error could occur and how to minimise the propagation of error across different stages (e.g. photographing, digitizing, translating data to analysis software). And then to work this into your pilot study.

Here we use the Procrustes ANOVA function to learn about how to look at measurement error and check for repeatability, and in doing so learn also about nested ANOVAs. 

## Example: 
Let's say you are taking photographs of your specimens. They are rather rounded and so it is hard to place them flat on the table to photograph from above. Issue 1 here is whether the shape variation we observe in the photo is real or due to placing the specimen at slightly different angles. Then, when once you have the photograph you need to digitize the landmarks. Issue 2 is whether you put the landmarks in the same place every time (i.e. is your criteria for the landmark robust enough that its obvious where it should be placed on each specimen, and if you came back to the data a month or year later?)

In this instance we could take two sets of pictures, each time removing and positioning the specimen. And we could digitize each image twice, preferably in different sessions (another day or week). This would give us 4 sets of landmark data for each specimen.

If it were me, I would label the files:
              `Individual1_photo1_rep1.jpg`
              `Individual1_photo2_rep1.jpg`
              `Individual1_photo1_rep2.jpg` 
              `Individual1_photo2_rep2.jpg` 
              `Individual2_photo1_rep1.jpg` 
              `Individual2_photo2_rep1.jpg` etc.
Where I have the specimen ID of the individual, followed by which picture (photo1 or photo2) and then the digitizing replicate (rep1 or rep2).

### To test for differences between landmark sets:
1) Read the coordinate data into R (using geomorph's functions `readland.tps` or `readland.nts` for example). 
2) Use `gpagen` to perform a Procrustes Superimposition
3) Perform a Procrustes ANOVA using `procD.lm` in the style:

```{r eval = F}
procD.lm(Y.gpa$coords ~ ind:photo:rep)
# Y.gpa$coords is the 3D array of Procrustes residuals (shape data)
# ind is a vector containing labels for each individual
# photo is a vector designating whether the photo is 1 or 2
# rep is a vector designating whether the replicate is 1 or 2
```
Therefore, from the name scheme of the files above, `ind` would be `c("Individual1","Individual1","Individual1", "Individual1","Individual2","Individual2", ...)`, `photo` would be `c(1,2,1,2,1,2,...)` and `rep` would be `c(1,1,2,2,1,1,...)`

Tip! Use `strsplit` to make these classifier vectors from the photo names

See here we use `:` in the model term - this means we are performing a nested ANOVA. 

What we are looking for in the resulting ANOVA table is the values of the `Mean Squares (MS)` column. Compare the value for `ind:photo` and `ind:photo:rep` with `ind`. 

To calculate the repeatability of our digitizing ability, we subtract the MS of the photo term from the individual term and divide by two (because we have two replicates):
`(MS(ind) - MS(ind:photo:rep))/2  = Indvar`
Then we calculate the ratio of this value to the total MS:
`(Indvar / (MS(ind:photo:rep)+ Indvar)` 

The result is a value, which in good circumstances is somewhere above 0.95; a repeatability of 0.95 and thus 5% error.

The same can be done for the photos (`ind:photo`) but of course remember digitizing error is also in this term. This post is inspired by Chapter 9 of [The Green Book](http://www.sciencedirect.com/science/book/9780127784601), which I strongly recommend reading.

Remember, all this can be done by accessing the parts of the ANOVA table using regular R indexing. Dump the output of procD.lm into an object e.g. called res then res[,3] will be the MS values.

A Worked example for the most simple case of two sets of replicates from a single set of images, without symmetry:
```{r eval=F}
> library(geomorph)
> data <- readland.tps("XXX.txt", specID = "ID") # reading in a file
# There are 14 specimens, measured twice

> gpa <- gpagen(data) # perform GPA
> individuals <- dimnames(gpa$coords)[[3]] # individuals are the specimens
> rep.er <- procD.lm(gpa$coords ~ factor(individuals)) 
# in this case we only need individuals in here
Type I (Sequential) Sums of Squares and Cross-products

Randomization of Raw Values used

                    df   SS        MS       Rsq     F     Z    P.value
factor(individuals) 13 0.174008 0.0133852 0.95569 23.23 1.9735 0.001
Residuals           14 0.008067 0.0005762 
Total               27 0.182075

AOV <- rep.er$aov.table # save the ANOVA table from above
# Then calculate repeatability
((AOV$MS[1] - AOV$MS[2])/2) / (AOV$MS[2] + ((AOV$MS[1] - AOV$MS[2])/2))
[1] 0.9174561
# This is 92% repeatability
```

Typically, when one has multiple photos of each individual, it is simplest to set up a factorial model for the analysis. Say you have multiple individuals with 2 photos each. Digitize each photo twice. Now each individual has been digitized 4 times. Create 2 factors: Ind and Rep as: 

`Ind <- as.factor(c(Ind1,Ind1,Ind1,Ind1,Ind2,Ind2,Ind2,Ind2,Ind3,Ind3,Ind3,Ind3)) #etc. for individuals`
`Rep <- as.factor(c(1,2,1,2,1,2,1,2)) #etc. for replicate digitizing of each image. `

Run the analysis as above with the two terms
`procD.lm(coords ~ Ind:Rep)`
The MS terms are SS/df, which take into consideration the number of times each was digitized, and therefore need no further manipulation.

--- Emma Sherratt