NTS files are text files in one of the standard formats for geometric morphometrics. Reading NTS files into R using _geomorph_ can be complicated because there are **two file types**:

1) "**multiple specimen format**"  *.nts file containing two- or three-dimensional landmark coordinates for **one or more specimens**
(NTS file in the _multiple specimen format_ is allowed to contain data for only a single specimen, but it doesn't mean it is a _single specimen format_!)
2) "**single specimen format**" *.nts file containing two- or three-dimensional landmark coordinates for a **single specimen**

### They differ in their file header! 

This is how you can tell them apart (open in a text editor): 

_Multiple specimen format:_ The parameter line contains 5 or 6 elements, and must begin with a "1" to designate a rectangular matrix. The second and third values designate how many specimens (n) and how many total variables (p x k) are in the data matrix. The fourth value is a "0" if the data matrix is complete and a "1" if there are missing values. If missing values are present, the '1' is followed by the arbitrary numeric code used to represent missing values (e.g., -999). 

_Single specimen format:_ The parameter line contains 5 or 6 elements, and must begin with a "1" to designate a rectangular matrix. The second and third values designate how many landmarks (p) and the dimensions (k) of the data matrix. The fourth value is a "0" if the data matrix is complete and a "1" if there are missing values. If missing values are present, the '1' is followed by the arbitrary numeric code used to represent missing values (e.g., -999). 

## So what does this mean for using _geomorph_ functions?

Multiple specimen format: use `readland.nts(file)` 
Note that this function requires a single file name to be input. To read in several files of this format and concatenate together as a single 3D array read [this post](https://github.com/geomorphR/geomorph/wiki/Reading-multiple-data-files).

Single specimen format: use `readmulti.nts(filelist)`
Note that this function requires a character vector of file names to be input (can be made using `list.files`). This character vector can have a single file name, or many.

## Special NTS files: *.dta files in the written by IDAV Landmark Editor, and *.nts files written by Stratovan Checkpoint 
These files are _Multiple specimen format_. But they have incorrect header notation; every header is 1 n p-x-k 1 9999 Dim=3, rather than 1 n p-x-k 0 Dim=3, which denotes that missing data is in the file even when it is not. Users must change manually the header (in a text editor) before using this function.



