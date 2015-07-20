This page details the R packages and functions that are primarily used at MHS. 

> Note1: Another source of recommended packages can be found at [ComputerWorld](http://www.computerworld.com/article/2921176/business-intelligence/great-r-packages-for-data-import-wrangling-visualization.html).

## Fundamentals

* [__mmisc__](https://github.com/mattsigal/mmisc): Matt's Miscellanious Functions for MHS. This package contains functions written specifically for analyses commonly done at MHS.
* [__lobstr__](https://github.com/hadley/lobstr): Better 'str()'.
* [__devtools__](https://github.com/hadley/devtools): Necessary for package creation, and installing packages from GitHub.
* [__magrittr__](http://cran.r-project.org/web/packages/magrittr/vignettes/magrittr.html): To improve code readability, think about incorporating pipes (`%>%`).

## Data Import

* [__readr__](https://github.com/hadley/readr#readr): Read/write text data (*.csv, *.tsv, et cetera).
* [__haven__](https://github.com/hadley/haven#haven): Read/write SPSS, STATA, and Excel files.
* [__readxl__](https://github.com/hadley/readxl#readxl): Alternate package for reading Excel files.
* [__xlsx__](http://cran.r-project.org/web/packages/xlsx/index.html): Old approach for reading/writing Excel files.
* [__foreign__](http://cran.r-project.org/web/packages/foreign/foreign.pdf): Old approach for reading SPSS files.

> For a comparison of packages that deal with Excel data, see [this post](http://www.mango-solutions.com/wp/2015/05/r-the-excel-connection/).

## Data Creation

* [__wakefield__](https://github.com/trinker/wakefield): Simulate data with appropriate factor types.
* [__datasynthR__](https://github.com/jknowles/datasynthR): Simulate data from various distributions based upon supplied correlation matrix.

## Data Manipulation

* [__dplyr__](http://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html): Various data manipulation tasks ("split-apply-combine" approach).
* [__reshape2__](http://seananderson.ca/2013/10/19/reshape.html): Useful data conversions from long to wide format.
* [__stringr__](https://github.com/hadley/stringr#stringr): Text manipulation convenience functions.
* [__lubridate__](https://github.com/hadley/lubridate#lubridate): Date manipulation convenience functions.

## Basic Analyses

* [__stats__](https://stat.ethz.ch/R-manual/R-patched/library/stats/html/00Index.html): Built-in package with many useful functions.
* [__polycor__](http://cran.r-project.org/web/packages/polycor/polycor.pdf): Polychoric correlations

## Data Visualization

* [__ggplot2__](http://docs.ggplot2.org/current/): Core data visualization package.
* [__ggally__](http://cran.r-project.org/web/packages/GGally/GGally.pdf): Additional features for ggplot2, including multivariate matrices.
* [__lattice__](http://lattice.r-forge.r-project.org/Vignettes/src/lattice-intro/lattice-intro.pdf): Useful for faceted (conditional) plots.
* [__ggvis__](http://ggvis.rstudio.com/0.1/ggvis-basics.html): Interactive graphics.
* [__vcd__](http://cran.us.r-project.org/web/packages/vcdExtra/vignettes/vcd-tutorial.pdf): Functions for visualizing categorical data.
* [__circleplot__](http://martinwestgate.com/code/circleplot/): Functions for visualizing distance matrices.

## Latent Variable Models

### Item Response Theory

* [__mirt__](https://github.com/philchalmers/mirt/wiki): Multidimensional Item Response Theory.
* [__mirtCAT__](https://github.com/philchalmers/mirtCAT/wiki): Interface for setting up adaptive testing built on mirt framework.

### Factor Analysis and Structural Equation Modeling

* [__psych__](http://cran.r-project.org/web/packages/psych/vignettes/overview.pdf): Functions `fa()` and `fa.poly()` for exploratory factor analysis.
* [__lavaan__](http://lavaan.ugent.be/tutorial/index.html): LAtent VAriable ANalysis, core functions: `lavaan()`, `cfa()`.
* [__lavaan.survey__](http://cran.r-project.org/web/packages/lavaan.survey/index.html): Extension of lavaan for complex sampling designs.
* [__sem__](http://cran.r-project.org/web/packages/sem/sem.pdf): Alternative to lavaan. Faster but slightly more complicated.
* [__faoutliers__](https://github.com/philchalmers/faoutlier#faoutlier): Functions for finding case diagnostics.
* [__nFactors__](http://cran.r-project.org/web/packages/nFactors/index.html): Functions for determining number of factors from an EFA.
* [__semPlot__](http://sachaepskamp.com/semPlot/examples): Visualize various latent variable models.

## Presentation

* [__pander__](http://rapporter.github.io/pander/): Useful functions for converting various objects to Markdown.
* [__broom__](http://cran.r-project.org/web/packages/broom/vignettes/broom.html): Tidy data analysis output into data frame object.
* [__formattable__](https://github.com/renkun-ken/formattable): Add HTML formatting to a table object.
* [__editr__](https://github.com/swarm-lab/editR): Live preview editing for Markdown-based documents.

## Exploring CRAN

While the above packages serve as a good starting point, the list is far from comprehensive. Here are a few links that aid in finding packages that may be useful:

* [__METACRAN__](http://www.r-pkg.org/): See trending, new, and popular packages on CRAN.
* [__CRAN Task View__](https://cran.r-project.org/web/views/): Popular packages, sorted by topic.
  * [__Psychometrics Task View__](https://cran.r-project.org/web/views/Psychometrics.html): Psychometrics Task View.