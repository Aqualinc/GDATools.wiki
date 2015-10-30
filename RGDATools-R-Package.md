This code repository has been prepared to hold the R package called "GDATools".
Creation of the package was undertaken using [this site](http://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/)

After editing any of the code in the "local" directory, it should be committed to the local repository and then synchronised to the GitHub repository.

Loading of the package into R can be achieved by entering the following in R:
`library(devtools)`

`install_github('GDATools','Aqualinc')`

Note that sometimes after re-loading a package, and then the library the help documentation for the package doesn't work. The work around is to re-start RStudio, and reload the library. Annoying but true.
