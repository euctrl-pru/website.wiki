You need the following tools (instructions in the sections below):

* [git](#git-on-windows).
* [pandoc](#pandoc-on-windows).
* [ImageMagick](#imagemagick).
* [Jekyll](#jekyll-on-windows).
* [node & npm](#node-and-npm)


## Installation ##

### Prerequisites
[set you proxy environment variables](https://github.com/euctrl-pru/dotfiles/wiki/HTTP_PROXY-Setup), if not yet done.



### [Git](http://git-scm.com/) on Windows

* Download the **64 bit portable** version of [Git for Windows](https://github.com/git-for-windows/git/releases).
* Extract it in `C:\opt\git`



### Jekyll on Windows

The steps that follow are a subset of the instructions from [Julian Thilo](http://jekyll-windows.juthilo.com/) for installing Jekyll on Windows.

1. Download [Ruby](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-ruby) `v2.1.7`.
2. Extract it in `C:\opt\Ruby21-x64`).
3. [Update `PATH`](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) and prepend it with `C:\opt\Ruby21-x64\bin`.


1. download the [Ruby DevKit](http://rubyinstaller.org/downloads/) **for use with Ruby 2.0 and above (x64 - 64bits only)**
2. extract it in `C:\opt\RubyDevKit\`
3. follow the instructions from [here](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-the-ruby-devkit)


1. From a `PowerShell` or `cmd` terminal install `jekyll` and `bundler`:

   ```shell
   ~> gem install jekyll
   ~> gem install bundler
   ~> gem install wdm
   ```


### [Pandoc](http://johnmacfarlane.net/pandoc/) on Windows

1. Choose the most recent release with a windows installer from the [download page](https://github.com/jgm/pandoc/releases), i.e. `v1.14.0.1` and follow the installer instructions.
2. [Update `PATH`](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) and prepend `C:\Users\<userid>\AppData\Local\Pandoc\` (of course substitute `<userid>` with the relevant value)


### ImageMagick

1. Download the latest official **portable** version from the [download page](http://www.imagemagick.org/script/binary-releases.php#windows) pick the most recent version zip file, `ImageMagick-<version>-<patch level>-portable-Q16-x64.zip` (<version> is something like `6.9.2` and <patch level> could be like `4`).
2. Unzip it at `C:\opt\ImageMagick`

1. [update your `PATH`](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) and append `C:\opt\ImageMagick` to it


### Node and npm

1. Download the [latest `node.js`](http://nodejs.org/dist/latest/win-x64/)
2. Put it in `C:\opt\nodejs`
1.  [update your `PATH`](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup) and append `C:\opt\nodejs` to it

3. Download the [latest `npm` zip](http://nodejs.org/dist/npm/), i.e. [`npm-1.4.9`](http://nodejs.org/dist/npm/npm-1.4.9.zip)
1. Extract it in `C:\opt\nodejs`
1. Copy `C:\opt\nodejs\node_modules\npm\bin\node` in `C:\opt\nodejs`

1. From a `PowerShell` or `cmd` terminal upgrade `npm`:

   ```shell
   ~> npm config set registry http://registry.npmjs.org/
   ~> npm install -g npm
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