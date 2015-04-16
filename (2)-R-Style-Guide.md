# R Style Guide for MHS

Consistent style across projects allows for code to be more easily read, shared, and understood. The following guidelines are recommended for work done at MHS, and are based upon the style guide used at [Google](http://google-styleguide.googlecode.com/svn/trunk/Rguide.xml), and the recommendations proposed by [Hadley Wickham](http://adv-r.had.co.nz/Style.html), and [Bernd Bischl](https://github.com/tudo-r/PackagesInfo/wiki/R-Style-Guide).

## Set-Up

The following options were described in the [RStudio Guidelines](https://github.com/MHS-R/R-Guide/wiki/(1)-RStudio-Guidelines), and included here as reminders:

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
  * In `R`, `1` is actually stored as `1.0`, and is of type numeric instead of integer.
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