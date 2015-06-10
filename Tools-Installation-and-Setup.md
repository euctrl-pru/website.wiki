## Installation of development environment ##
You need
* [git](http://git-scm.com/) ([Git for Windows](https://msysgit.github.io/) if that is your working environment ... then also [GitHub for Windows](https://windows.github.com/) [ask IT Help desk, you need admin rights])
* [pandoc](http://johnmacfarlane.net/pandoc/), see instructions below.
* [Jekyll](http://jekyllrb.com/), see instructions below.

### Prerequisites
[set you proxy environment variables](https://github.com/euctrl-pru/dotfiles/wiki/HTTP_PROXY-Setup), if not yet done.

### Jekyll on Windows
The steps that follow are a subset of the instructions from [Julian Thilo](http://jekyll-windows.juthilo.com/) for installing Jekyll on Windows.

1. install [Ruby](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-ruby) `v2.1.6` in `C:\opt\Ruby21-x64`)
1. install the Ruby DevKit for Ruby 2.0 64 bits in `C:\opt\RubyDevKit\` as described [here](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/#install-the-ruby-devkit).
1. From a `PowerShell` or `cmd` terminal install `jekyll` and `bundler`:

   ```shell
   ~> gem install jekyll
   ~> gem install bundler
   ~> gem install wdm
   ```

### Pandoc on Windows
Choose the most recent release with a windows installer from the [download page](https://github.com/jgm/pandoc/releases), i.e. `v1.14.0.1` and install it.


### Test the Installation
* First clone the repo (somewhere in your HOME dir)

   ```shell
   ~> cd C:\myrepos
   ~> git clone --recursive https://github.com/euctrl-pru/website.git
   ```

* install the required gems
   ```shell
   ~> cd website
   ~> bundler install
   ```

* config the site url to `localhost` in `_config.yml`
   
   Change from
   
   ```yml
   url: "https://euctrl-pru.github.io" # the base hostname & protocol for your site
   # url: http://localhost:4000
   ```

   to

   ```yml
   # url: "https://euctrl-pru.github.io" # the base hostname & protocol for your site
   url: http://localhost:4000
   ```

* build and serve the site

   ```shell
   ~> bundle exec jekyll build
   ~> bundle exec jekyll serve
   ```

* point your browser to [http://localhost:4000](http://localhost:4000)

## Development ##
We clone `website` and work there (see [Workflow](wiki/Workflow)). When happy we save the result in `euctrl-pru.github.io`.

## Optional tools
For working from the command line, see [hub](https://hub.github.com/) and [relevant binaries](https://github.com/github/hub/releases)
