This page details the R packages and functions that are primarily used at MHS.

## Fundamentals

* __lobstr__: Better 'str()'. [(link)](https://github.com/hadley/lobstr)
* __devtools__: Necessary for package creation, and installing packages from GitHub. [(link)](https://github.com/hadley/devtools)

## Data Import

* __readr__: Read/write text data (*.csv, *.tsv, et cetera).
* __haven__: Read/write SPSS, STATA, and Excel files.
* __xlsx__: Old approach for reading/writing Excel files.
* __foreign__: Old approach for reading SPSS files.

## Data Manipulation

* __dplyr__: Various data manipulation tasks.
* __reshape2__: Useful data conversions from long to wide format.
* __stringr__: Text manipulation convenience functions.
* __lubridate__: Date manipulation convenience functions.

## Data Visualization

* __ggplot2__: Core data visualization package.
* __ggally__: Additional features for ggplot2, including multivariate matrices.
* __lattice__: Useful for faceted plots.
* __ggvis__: Interactive graphics.

## Latent Variable Models

### Item Response Theory

* __mirt__: Multidimensional Item Response Theory.
* __mirtCAT__: Interface for setting up adaptive testing built on mirt framework.

### Factor Analysis and Structural Equation Modeling

* __lavaan__: LAtent VAriable ANalysis, core functions: lavaan(), cfa().
* __sem__: Alternative to lavaan. Faster but slightly more complicated.

## Presentation

* __pander__: Useful functions for converting various objects to Markdown.
* __broom__: Tidy data analysis output into data frame object.