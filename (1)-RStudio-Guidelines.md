This page details settings and conventions to use when working with RStudio at MHS.  As work is conducted across platforms, it is useful for instances of RStudio be as similar as possible across computers.

## Installation Options and Notes

* Installing RStudio does require administrator rights.
* During the installation, you will be asked:

> QUOTE

and

> QUOTE

Both of these defaults are OK, and mean...

## RStudio Configuration

Once RStudio is installed, navigate to _Tools_ -> _Options_ and note the following recommendations:

__Encoding__: Change the default encoding to UTF-8.  If a project requires a different encoding due to the use of special characters, document this explicitly at the top of your script.
__Spacing__: Set tab spacing to 2 characters.
__Output__: Set to 'knitr', not 'sweave'.

## Other Recommendations

If you want to have the option to export to PDF, you will need to install LaTeX (insert link).  This does require administrator rights.