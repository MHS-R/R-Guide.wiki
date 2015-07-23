This page details settings and conventions to use when working with [RStudio](http://www.rstudio.com/) at MHS.  As work is conducted across platforms, it is useful for instances of RStudio be as similar as possible across computers.

## Installation Options and Notes

* Installing RStudio does require administrator rights.
* There are no configuration options to set during the installation.
* Optional: Instead of the latest stable version, try the latest [Preview Release](http://www.rstudio.com/products/rstudio/download/preview/) build, which generally has additional (and quite useful) features.

## RStudio Configuration

Once RStudio is installed, navigate to _Tools_ then _Global Options_. In this pane, there are many configuration options for setting up RStudio. We note the following recommendations:

__General Tab__. This pane pertains to general settings for running RStudio.  The following options are recommended:

* Set your `Default Working Directory` to a meaningful place (e.g., a dedicated R folder, somewhere in your Dropbox, etcetera).
* As we often switch between projects, __uncheck__:
<br>`Restore most recently opened project at startup`
<br>`Restore previously open source documents at startup`
<br>`Restore .RData into workspace at startup`
* Set `Save workspace to .RData on exit` to __Never__.
* If you leave `Always save history` checked, RStudio will create a hidden file in your working directory of your command history and load it when it launches. This is OK.
* __IMPORTANT__ Set `Default text encoding` to __`UTF-8`__.  UTF-8 is the standard for cross-compatible text encoding [see the World Wide Web Consortium's information page](http://www.w3.org/International/questions/qa-what-is-encoding.en#how).
  * NOTE: If your project requires a different encoding due to the use of special characters, document this explicitly at the top of your script.

__Code Editing Tab__. This tab pertains to coding in RStudio, with sub-panels for _Editing_, _Display_, _Completion_, and _Diagnostics_.

* __Editing Panel__
  * Make sure `Insert spaces for tab` is __checked__ and `Tab width` is set at __2__
  * Make sure `Ensure that source files end with newline` is __checked__
  * Many options here are up to your personal preference (e.g., requesting RStudio to insert matching parentheses and quotation characters, or to auto-indent code after pasting it in). If these convenience features annoy you, turn them off.
* __Display Panel__
  * __Check__ `Show line numbers` (this is very useful for debugging!)
  * __Check__ `Show margin` and set the margin width to 100 characters. If code extends past this margin, you should put it on a new line.
* __Completion Panel__
  * These options configure RStudio's code autocomplete functionality (try typing the name of a function and then hit `tab` on your keyboard!)
  * For now, the defaults are good
* __Diagnostics Panel__
  * This feature adds "flags" that may indicate mechanical issues with your code.  It is a new feature; feel free to enable/disable them as desired.

__Appearance Tab__. Generic appearance options; use to change the default zoom level, editor font, font size, and editor theme.
  * I prefer dark themes (such as `Cobalt`), but there are many to choose from!

__Pane Layout Tab__. Allows you to configure RStudio's pane layout. I prefer `Console` on the upper left and `Source` on the lower left.

__Packages Tab__. Default options for installing and managing R packages.

* Set `CRAN mirror` to __`Canada (ON) - University of Toronto`__
* The remaining options pertain to package development, and their defaults are fine.

__Sweave Tab__. Options pertaining to how RStudio will compile reports generated via Markdown files.

* Set `Weave Rnw files using` to __knitr__.
* Set `Typeset LaTeX into PDF using:` to __pdfLaTeX__.
* I have `Clean auxiliary output after compile`, `Enable shell escape commands`, and `Insert numbered sections and subsections` __unchecked__.

__Spelling Tab__. Options for the built-in spell-checker.

* Set `Main dictionary language` to __English (United States__).

__Git/SVN Tab__. This tab enables version control functionality via Git or SVN. This is not yet supported at MHS so you can __uncheck__ `Enable version control interface for RStudio projects`.

__Publishing Tab__. This is for publishing reports to www.shinyapps.io, and not necessary for our work at MHS.

## RStudio + LaTeX

If you want to have the option to export to PDF, you will need to install LaTeX ([MiKTeX](http://miktex.org/download), on Windows).  This does require administrator rights.

## RStudio + Git

If you are interested in configuring a version control system to work in conjunction with RStudio, Git is highly recommended.  See [this link](http://www.datasurg.net/2015/07/13/rstudio-and-github/) for details on setting this up.