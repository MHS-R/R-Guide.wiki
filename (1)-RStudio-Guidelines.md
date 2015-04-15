This page details settings and conventions to use when working with RStudio at MHS.  As work is conducted across platforms, it is useful for instances of RStudio be as similar as possible across computers.

## Installation Options and Notes

* Installing RStudio does require administrator rights.
* During the installation, you will be asked:

> QUOTE

and

> QUOTE

Both of these defaults are OK, and mean...

## RStudio Configuration

Once RStudio is installed, navigate to _Tools_ -> _Global Options_. In this pane, there are many configuration options for setting up RStudio. We note the following recommendations:

__General Tab__. This pane pertains to general settings for running RStudio.  The following options are recommended:

* Set your `Default Working Directory` to a meaningful place (e.g., a dedicated R folder, somewhere in your Dropbox, etcetera).
* As we often switch between projects, __uncheck__:
<br>`Restore most recently opened project at startup`
<br>`Restore previously open source documents at startup`
<br>`Restore .RData into workspace at startup`
* Set `Save workspace to .RData on exit` to __Never__.
* If you leave `Always save history` checked, RStudio will create a hidden file in your working directory of your command history and load it when it launches. This is OK.
* __IMPORTANT__ Set `Default text encoding` to __`UTF-8`__.  UTF-8 is the standard for cross-compatible text encoding [see the World Wide Web Consortium's information page](http://www.w3.org/International/questions/qa-what-is-encoding.en#how).

__Code Tab__.

__Appearance Tab__.

__Panel Layout Tab__.

__Packages Tab__.

__Sweave Tab__.

__Spelling Tab__.

__Git/SVN Tab__.

__Publishing Tab__.

__Encoding__: Change the default encoding to UTF-8.  If a project requires a different encoding due to the use of special characters, document this explicitly at the top of your script.
__Spacing__: Set tab spacing to 2 characters.
__Output__: Set to 'knitr', not 'sweave'.

## Other Recommendations

If you want to have the option to export to PDF, you will need to install LaTeX (insert link).  This does require administrator rights.