## Installing R

1. Download `R` from [CRAN](http://cran.r-project.org/bin/windows/base/).
2. Install `R` on your computer.
  * NOTE: Feel free to install `R` to somewhere _outside_ your `Program Files` directory. If you do this, you will be able to update the application without requiring administrator privileges. 
3. Install the latest version of [RTools](http://cran.r-project.org/bin/windows/Rtools/).

## Updating R

With each major release of `R`, the location for installed packages changes due to the change in version number. To ease the update process, use the `installR` package (Windows only).  This will automatically check for updates to `R`, walk you through their installation, copy over your libraries, and restart the service.

```splus
install.packages("installr")
library("installr")
updateR()
```

For more details about how this package works, visit [this page](http://www.r-statistics.com/2013/03/updating-r-from-r-on-windows-using-the-installr-package/).