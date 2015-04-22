This page details the R packages and functions that are primarily used at MHS.

## Fundamentals

* [__lobstr__](https://github.com/hadley/lobstr): Better 'str()'.
* [__devtools__](https://github.com/hadley/devtools): Necessary for package creation, and installing packages from GitHub.
* __magrittr__: To improve code readability, think about incorporating pipes (`%>%`).

## Data Import

* __readr__: Read/write text data (*.csv, *.tsv, et cetera).
* __haven__: Read/write SPSS, STATA, and Excel files.
* __xlsx__: Old approach for reading/writing Excel files.
* __foreign__: Old approach for reading SPSS files.

## Data Manipulation

* __dplyr__: Various data manipulation tasks ("split-apply-combine" approach).
* __reshape2__: Useful data conversions from long to wide format.
* __stringr__: Text manipulation convenience functions.
* __lubridate__: Date manipulation convenience functions.

## Basic Analyses

* __stats__: Built-in package with many useful functions.
* __polycor__: Polychoric correlations

## Data Visualization

* __ggplot2__: Core data visualization package.
* __ggally__: Additional features for ggplot2, including multivariate matrices.
* __lattice__: Useful for faceted (conditional) plots.
* __ggvis__: Interactive graphics.
* __vcd__: Functions for visualizing categorical data.

## Latent Variable Models

### Item Response Theory

* __mirt__: Multidimensional Item Response Theory.
* __mirtCAT__: Interface for setting up adaptive testing built on mirt framework.

### Factor Analysis and Structural Equation Modeling

* __psych__: Functions `fa()` and `fa.poly()` for exploratory factor analysis.
* __lavaan__: LAtent VAriable ANalysis, core functions: `lavaan()`, `cfa()`.
* __lavaan.survey__: Extension of lavaan for complex sampling designs.
* __sem__: Alternative to lavaan. Faster but slightly more complicated.
* __faoutliers__: Functions for finding case diagnostics.
* __nFactors__: Functions for determining number of factors from an EFA.
* __semPlot__: Visualize various latent variable models.

## Presentation

* __pander__: Useful functions for converting various objects to Markdown.
* __broom__: Tidy data analysis output into data frame object.