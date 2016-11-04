> [Wiki](Home) ▸ **Tools Installation and Setup**

You need the following tools (instructions in the sections below):

* [git](#git-on-windows).
* [Jekyll](#jekyll-on-windows).
* [SQLcl](#oracle-sqlcl)
* [R and RStudio Desktop](#r-and-r-studio)
* [general configs](#general-configs)


## Installation ##

### Prerequisites
[set you proxy environment variables](https://github.com/euctrl-pru/dotfiles/wiki/HTTP_PROXY-Setup), if not yet done.


### [Git](http://git-scm.com/) on Windows

* Download the **64 bit portable** version of [Git for Windows](https://github.com/git-for-windows/git/releases).
* Extract it in `C:\opt\git`

#### Test it!

* Open the Git for Windows shell from your Start menu
* Create a new folder for your repositories called `C:\repos`
* Execute the following command on the shell:
  
  ```shell
  $ cd /c/repos/
  $ git clone https://github.com/euctrl-pru/website.git
  ```

   If all goes well you will now have a local copy of your website repository in the specified folder

### Jekyll on Windows

The steps that follow are a subset of the instructions from [Julian Thilo](http://jekyll-windows.juthilo.com/) for installing Jekyll on Windows.

1. Download [RubyInstaller](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-ruby) `v2.2.x`.
2. Install it in `C:\opt\Ruby22-x64`).
3. [Update `PATH`](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) and prepend it with `C:\opt\Ruby22-x64\bin`.


1. download the [Ruby DevKit](http://rubyinstaller.org/downloads/) **for use with Ruby 2.0 and above (x64 - 64bits only)**
2. extract it in `C:\opt\RubyDevKit\`
3. follow the instructions as from [here](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-the-ruby-devkit) in a MS Windows terminal:

   ```shell
   C:\Users\xyzzy> cd C:\opt\RubyDevKit\
   C:\opt\RubyDevKit> ruby dk.rb init
   ```

   Edit the generate `config.yml` file and put at the end:

   ```text
   - C:/opt/Ruby22-x64
   ```

   Then run:

   ```shell
   C:\opt\RubyDevKit> ruby dk.rb install
   ```


1. From a `PowerShell` or `cmd` terminal install `jekyll` and `bundler`:

   ```shell
   ~> gem install jekyll
   ~> gem install bundler
   ~> gem install wdm
   ```


### Oracle SQLcl
1. Download [Command Line - SQLcl](http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html) 
1. Unzip it under `C:\opt\`, it will create a folder like `C:\opt\sqlcl-4.2.0.16.175.1027-no-jre`
1. Update PATH with `C:\opt\sqlcl-4.2.0.16.175.1027-no-jre\sqlcl\bin` (according to the version you installed)


### Oracle SQL Developer (optional, i.e. if you do not have TOAD)
See [this page](https://github.com/euctrl-pru/dotfiles/wiki/Setup#oracle-sql-developer)


### R and R Studio
Follow the instruction from [Swirl](http://swirlstats.com/students.html) or just do the following:

* R
  * Download the R **installer** from [here](https://cran.rstudio.com/bin/windows/base/) (MS Windows)
    (it will work even without admin rights.)
  * Install it under `c:\opt\R`, something like like `C:\opt\R\R-3.2.2`

* RStudio
  * Download the RStudio **zip** file from [here](https://www.rstudio.com/products/rstudio/download/)
  * Unzip it under `c:\opt\R`, so that it will end up to something like like `C:\opt\R\RStudio-1.0.44`

* RTools (needed for installation of packages from source)
  * Download the RTools from [here](https://cran.rstudio.com/bin/windows/Rtools/), take the
    latest frozen version compatible with the above version of R, i.e. `RTools33.exe`
  * Install it under `C:\opt\R\Rtools33` (select the option to update `PATH`)

## General Configs

* `git push` will push commits and tags at the same time:

  ```shell
  $ git config --global push.followTags true
  ```

## Test the Installation
* See [[Workflow Initialization]]
* in case you get the following error `Liquid Exception: incompatible character encodings: UTF-8 and IBM437` execute the following:

   ```bash
   $ /c/Windows/System32/chcp.com 65001
   ```

* install the required gems

   ```shell
   ~> cd website
   ~> bundler install
   ```

* build and serve the site

   ```shell
   ~> bundle exec jekyll build
   ~> bundle exec jekyll serve
   ```

* point your browser to [http://localhost:4000](http://localhost:4000)

## Development ##
We clone `website` and work there (see [[Contributor Workflow]]). When happy we save the result in `euctrl-pru.github.io`.

## Optional tools
For working from the command line, see [hub](https://hub.github.com/) and [relevant binaries](https://github.com/github/hub/releases)
