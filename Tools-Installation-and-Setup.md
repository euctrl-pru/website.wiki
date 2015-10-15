## Installation of development environment ##
You need (instructions in the sections below)
* [git](http://git-scm.com/) ([Git for Windows](https://msysgit.github.io/) if that is your working environment ...): Take the **64 bit portable** version.
* [pandoc](http://johnmacfarlane.net/pandoc/), see instructions below.
* [ImageMagick]()
* [Jekyll](http://jekyllrb.com/), see instructions below.

### Prerequisites
[set you proxy environment variables](https://github.com/euctrl-pru/dotfiles/wiki/HTTP_PROXY-Setup), if not yet done.

### Jekyll on Windows
The steps that follow are a subset of the instructions from [Julian Thilo](http://jekyll-windows.juthilo.com/) for installing Jekyll on Windows.

1. install [Ruby](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-ruby) `v2.1.6` in `C:\opt\Ruby21-x64`)

1. install the Ruby DevKit for Ruby 2.0 64 bits in `C:\opt\RubyDevKit\` as described [here!!!!](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-the-ruby-devkit)

1. From a `PowerShell` or `cmd` terminal install `jekyll` and `bundler`:

   ```shell
   ~> gem install jekyll
   ~> gem install bundler
   ~> gem install wdm
   ```

### Pandoc on Windows
Choose the most recent release with a windows installer from the [download page](https://github.com/jgm/pandoc/releases), i.e. `v1.14.0.1` and install it.



### ImageMagick

Download and install the latest official **portable** version (`6.9.2-4` at the time of this writing):

1. from the [download page](http://www.imagemagick.org/script/binary-releases.php#windows) pick the most recent version zip file, `ImageMagick-<version>-<patch level>-portable-Q16-x64.zip` (<version> is something like `6.9.2` and <patch level> could be like `4`), and unzip it at `C:\opt\ImageMagick`

1. [update your PATH](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) in order to append `C:\opt\ImageMagick` to it

### Test the Installation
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