> [Wiki](Home) ▸ **Tools Installation and Setup**

## Prerequisites

### Environment Variables

Find the panel where to [edit the environment variable](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup#findeditenv)
Set or append to them as follows:

* Set `HOME` to `C:\Users\<user id>`. Of course substitute `<user id>` with you PC account id (**without** the Domain [i.e. `SKY`])
* Set `HTTP_PROXY` and `HTTPS_PROXY` (**Note**: `http://`) to
   
   ```txt
     http://<user id>:<password>@pac.eurocontrol.int:9512
   ```
   Of course substitute `<user id>` with you PC account id (**without** the Domain [i.e. `SKY`]), and `<password>` with you PC login password
* Set `OSDRIVE` to `C:`
* Set `R_VERSION` to the version of R installed by IT, i.e. `R-3.5.1` (and change it whenever we will ask for an upgrade)
* Set `R_LIBS_USER` to
   - `%HOME%\Documents\R\win-library\3.5`  (eventually create the relevant folders)
   - `C:\Program Files\R\%R_VERSION%\library`
* Append to `Path` (create it if it does not exist)
   - the result of `shortPathName("C:/Program Files/Rtools/bin")` with one single `\`, i.e. `C:\PROGRA~1\Rtools\bin\`
   - `%OCI_LIB64%`
   - the result of `shortPathName("C:/Program Files/Rtools/mingw_64/bin")` with one single `\`, i.e.  `C:/PROGRA~1/Rtools/mingw_64/bin`
* Set `OCI_LIB64` to the result of `shortPathName("C:/Program Files/instantclient_12_2")` with one single `\`, i.e. `C:\PROGRA~1\INSTAN~1`
* Set `BINPREF` to `C:/PROGRA~1/Rtools/mingw_$(WIN)/bin/`

## Pre-installed tools ##

IT Help Desk should have already pushed the following tools on your machine:

* [git](https://gitforwindows.org/)
* [R](https://www.r-project.org/) and [RStudio Desktop](https://www.rstudio.com/products/rstudio/)
* [Oracle SDK](https://www.oracle.com/technetwork/database/database-technologies/instant-client/overview/index.html)

### Checks

* make sure Rtools is installed and can be found by R/RStudio, execute in the R (eventually installe `pkgbuild`):

```
pkgbuild::find_rtools()
```

## ROracle
In order to be able to access our Oracle databases from R, you need to install the `ROracle` package.
It needs source code compilation, and here are the steps to install it:

* ROracle
  * edit `C:/opt/R/R-3.3.2/etc/$Arch/Makeconf` file appropriately to point to the corresponding
    compiler for your machine's architecture (check with `wmic os get osarchitecture`, it should say
    something like `64-bit` then `$Arch` above is `x64`) - this is new with the new toolchain we use with R >= 3.3.0:
    ```shell
    > BINPREF ?= c:/Rtools/mingw_64/bin/
    ```
  * From within RStudio
    * Check whether you development environment is ok:
      ```shell
      > system('g++ -v')
      Using built-in specs.
      COLLECT_GCC=C:\opt\R\Rtools33\GCC-46~1.3\bin\G__~1.EXE
      COLLECT_LTO_WRAPPER=c:/opt/r/rtools33/gcc-46~1.3/bin/../libexec/gcc/i686-w64-mingw32/4.6.3/lto-wrapper.exe
      Target: i686-w64-mingw32
      Configured with: /data/gannet/ripley/Sources/mingw-test3/src/gcc/configure ....
      Thread model: win32
      gcc version 4.6.3 20111208 (prerelease) (GCC) 
      ```

      ```shell
      > system('where make')
      C:\opt\R\Rtools33\bin\make.exe
      ```

    * Install the `devtools` package:

      ```shell
      > install.packages("devtools")
      > library(devtools)
      > find_rtools()
      [1] TRUE
      ```

    * Install the `ROracle` package:

      ```shell
      > install.packages("ROracle")
      ```
      and test it:

      ```shell
      > library(ROracle)
      > drv <- dbDriver("Oracle")
      > con <- dbConnect(drv, "prutest", "youknowthepassword", dbname="porape5")
      > rs <- dbSendQuery(con, "select sysdate from dual")
      > fetch(rs)
                    SYSDATE
      1 2016-11-04 12:58:25
      ```

      and disconnect at the end:

      ```shell
      > dbDisconnect(con)
      ```

## Other packages
If you develop an R package you need the following tools:
   * Ghostscript, qpdf and relevant ENV vars `R_GSCMD`, `R_QPDF`. See [this link](https://stat.ethz.ch/R-manual/R-devel/library/tools/html/compactPDF.html)

