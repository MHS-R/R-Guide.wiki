# R Style Guide for MHS

Consistent style across projects allows for code to be more easily read, shared, and understood. The following guidelines are recommended for work done at MHS, and are based upon the style guide used at [Google](http://google-styleguide.googlecode.com/svn/trunk/Rguide.xml), and the recommendations proposed by [Hadley Wickham](http://adv-r.had.co.nz/Style.html), and [Bernd Bischl](https://github.com/tudo-r/PackagesInfo/wiki/R-Style-Guide).

## Set-Up

The following options were described in the [RStudio Guidelines](https://github.com/MHS-R/R-Guide/wiki/(1)-RStudio-Guidelines), and included here as reminders:

* __Character Encoding__: Ensure that the default encoding for RStudio is set to UTF-8.
* __Line Length__: Maximum line length should be set at 100 characters.
* __Tab Width__: Tabs should be converted to spaces and tab width set at 2. 

## File Structure

__Language__: Code, documentation, file names, and file directories  should always be written in English.

__File Names__:  File names must always be meaningful, and concise. Refrain from using special characters (including spaces). Instead, stick to [a-z], [A-Z], [0-9] and use [_] or [-] to separate words. 

```splus
# Good
fit-models.R
RSI-invariance-report.Rmd

# Bad
foo.r
stuff.Rmd
RSI Invariance Report (April,2015).by Matt.Rmd
```

* __Extensions__ : If a script is prepared that primarily contains functions to be used across projects, it should end in ```.R```. Otherwise, it is highly recommended that new scripts be written in RMarkdown (to allow better documentation, and easier export to reports), and should end in ```.Rmd```. ```R``` Data files should end in ```.RData```, not ```.rdata``` or ```.rda``` or something else.

* __Sequential Files__: If files need to be run in sequence, prefix them with numbers:
```splus
0-download.R
1-parse.R
2-explore.R
```

* __Organization__: When beginning a new project, create a directory for it. Ensure that your ```.Rmd``` file, as well as all of the required data files are contained within it.

* __Loading Libraries__: Always put `library` and `source` lines in a "header" block at the beginning of your scripts. First the `library` statements, then the `source` statements. 
  * NEVER use absolute file paths in your source statements. 
  * It is preferable to enclose the package name in quotation marks.
   ```splus
   # Good:
   library("MASS")
   library("mirt")
   source("foo.R")
   source("bar.R")
   source("lib/helpers.R")

   # Bad:
   library(MASS)
   source("C:/Documents and Settings/Joe/Desktop/myproject/foo.R")
   ```

## Naming Conventions

* __Variable Names__: When naming objects (such as dataframes, or columns within a dataframe), use lowercase letters, and separate words with an underscore (_).
  * Names should be meaningful, but concise.

* __Function Names__: Functions are named in "verb style", written in [camelCase](http://en.wikipedia.org/wiki/CamelCase), beginning with a lowercase letter. 
  * Function names should be meaningful, but concise.
   ```splus
   # Good:
   doThatThing()

   # Bad:
   doThatThingYouKnowWhatIMeanItIsReallyCool()
   dtt()
   do.that.thing()
   dothatthing()
   do_that_thing()
   ```

## Stylistic Conventions

* __Indentation__: Always indent one level after opening a curly brace and remove one level after closing one. Indentation width is one tab width, which is 2 spaces. When a line break occurs inside parentheses, do not align the wrapped line with the first character inside the parenthesis, but also indent 2 spaces.
   ```splus
   # Good:
   for (i in 1:3) {
     y = y + i
   }

   doThatThing(arg1 = "a_long_string_is_passed", arg2 = "a_long_string_is_passed_here_too",
     arg3 = "another_long_string")

   # Bad:
   for (i in 1:3) {
   y = y + i
   print("foo")
   }

   doThatThing(arg1 = "a_long_string_is_passed", arg2 = "a_long_string_is_passed_here_too",
                arg3 = "another_long_string")
   ```
* __Strings__: Define strings with double quotes, so `"hello"` instead of `'hello'`.
* __Abbreviations__: Always use `TRUE` and `FALSE` instead of `T` and `F`.
* __Integers__: Always write integers as `1L` instead of `1`
  * In `R`, `1` is actually stored as `1.0`, and is of type `numeric` not `integer`.
* __Sequences__: Use `1:3` instead of `c(1:3)` (`1:3` is already an (integer) vector).
* __Assignment Operator__: Use `<-` instead of `=` for assignments.
   ```splus
   # Good:
   a <- 3
   # Bad:
   a = 3
   ```

* __Spacing__:
  * Place one space on each side of most binary operators (`=`, `==`, `+`, `-`, etc).
  * This also applies when passing named arguments to functions, e.g., `f(foo = 5)`.
  * Otherwise, no space before a comma, one space after a comma.
   ```splus
   # Good:
   a = 3
   f(a, b)
   f(a + b)
   f(arg = "value")
   if (a == b) {
     ...
   }

   # Bad:
   a=3
   a =3
   f(a,b)
   f(a , b)
   f(a+b)
   if (a==b) {
     ...
   }
   ```
   * __Exceptions__: For readability purposes, the following are all acceptable deviations from the above guidelines.
   ```splus
   1:n
   2^k
   x[i+1, j-1]
   1:(i+1)
   ```
   * __Whitespace and Parentheses__: Do not put whitespaces before or after the parenthesis `(` and `)` when defining or calling functions.
   ```splus
   # Good:
   doIt(1, 4)
   
   # Bad:
   doIt( 1, 4 )
   doIt (1, 4)
   ```
   * __Line Use__: Put every statement or command on its own line, and do _not_ put a semicolon or a period at the end of a statement.
   ```splus
   # Bad:
   x = 1;
   x = 1; y = 2; z = 3
   ```
   * __Structure__: Use whitespace for structure. Do not put arbitrary empty lines in your code, but instead use them sparsely to structure your code into "blocks of actions" that make sense. Usually, you want to put at least a short comment line before such a block that explains its contents.

* __Indexing Blocks__: Indexing blocks is helpful for navigating in a long script. The navigation panel for blocks is at the bottom left corner of the R script pane. 
  * When writing a RMarkdown code, you can index a block by including the name of the header/block after 'r ' within the curly braces.
  * When writing a R script, you can index a block by using a single '#', following by the name of your header/block, followed by four '=' (i.e., '====').

* __Comments__: Utilize RMarkdown to describe your code, utilizing the formatting options available to you. If comments are necessary within an `R` chunk, begin a new line, use a single `#` (not two `##`), then one space, on the same level of indentation as the code you comment, to start a comment line.
  * Usually, you should not put a comment on the same line as the code you comment.

* __Curly Braces__: Used when defining loops and functions, the opening curly brace should go on the same line as the respective syntactic element it belongs to and never on its own line. Always have one space before the opening brace `{`. The closing curly brace `}` goes on its own line, except if it occurs before an `else` statement (see the following point on `if` statements).

   ```splus
   # Good:
   for (i in 1:3) {
     y = y + i
   }
   
   # Bad:
   for (i in 1:3) {y = y + i}

   for (i in 1:3){
     y = y + i
   }

   for (i in 1:3)
   {
     y = y + i
   }
   ```
* __Control Functions__ (`if`, `while`, `repeat`): 
   * Put a single space in between `if`, `while`, `repeat` and its following, opening parenthesis, `(`.
   * Do not write `if (ok == TRUE)` if `ok` already is a boolean value, write `if (ok)`.
   * If the body of the statement consists of only one line, the language allows us to omit the curly braces. This can be a good thing if it keeps the code together (less scrolling is better reading and understanding), but you should only use this when the code structure is very simple, not with, e.g., complicated, nested `if` statements. If you use it, always put the single line body on a separate line and indent it.
   * If in doubt, always use the braces. If you use curly braces with `else`, the curly brace before the `else` goes on the same line as the `else`.

   ```splus
   # Good:
   if (condition) {
     ...
   }

   if (condition) {
     ...
   } else {
     ...
   }

   # Occasionally OK:
   if (condition)
     x = 1

   for (i in 1:10) {
     ...
   }

   while (not.done) {
     ...
   }

   # Bad:
   if(condition) {
     ...
   }

   if (condition) {
     ...
   }
   else {
     ...
   }
   ```

## General Guidelines

* __Global Variables__: Never use global variables, the `<<-` operator, or `attach()`.
* __# FIXME__: If you are reading a coworker's code and find something that requires attention, comment the problem and add a `# FIXME:` comment line that describes the issue.

## Working with Functions

Some work at MHS requires the creation of new functions.  When doing so, adhere to the following conventions:

* __File Storage__: Try to put one single function definition into one `.R` file. Name the file like the function. If you have some very short helper functions you can deviate from this.
* __Function Arguments__: 
  * Names should be concise, but meaningful.
  * If defaults can apply, indicate them and their behaviour.
* __Function Documentation__:
  * Use [roxygen2](http://cran.r-project.org/web/packages/roxygen2/index.html) to document your functions. 
  * A good starting point to get familiar with documenting R code is the documentation section of the [chapter about R package development](http://adv-r.had.co.nz/#package-development) from _Advanced R_ (Wickham, 2015).
* __Return Statement__: Try to explicitly use the `return` statement and do not rely on `R`'s convention to return the value of the last evaluated expression of the called function, especially if your function is longer and you `return` in multiple places.
  * Deviate if your function is shorter, e.g., for short anonymous functions.
  * If your function is more like a procedure, i.e., it has no meaningful return value, return `invisible(NULL)`.
