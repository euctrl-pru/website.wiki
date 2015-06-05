## Organization of the repositories ##
We have two repositories:

1. `website`: where the ([Jekyll](http://jekyllrb.com/)) sorces reside
2. `euctrl-pru.github.io`: where the statically generated site is version controlled and served by [GitHub](http://github.com) (see [GitHub Pages](https://pages.github.com/))


## Installation of development environment ##
You need
* [git](http://git-scm.com/)
* [pandoc](http://johnmacfarlane.net/pandoc/)
* [Jekyll](http://jekyllrb.com/)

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

1. Install [Git for Windows](https://msysgit.github.io/) preferably under `C:\opt\Git`
1. open a fresh new terminal
1. go to the folder where you will work on the website, i.e. `C:\opt\msys64\home\id\git` (`git` is the folder where I clone all my repos; make your own choices)

   ```shell
   ~> cd C:\opt\msys64\home\spi\git
   ```

### Pandoc on Windows
Choose the most recent release with a windows installer from the [download page](https://github.com/jgm/pandoc/releases), i.e. `v1.14.0.1` and install it.


### Test the Installation
* First clone the repo (somewhere in your HOME dir)

   ```shell
   ~> cd C:\opt\msys64\home\spi\git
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
   ~> jekyll serve
   ```

* point your browser to [http://localhost:4000](http://localhost:4000)

## Development ##
We clone `website` and work there (see [Workflow](wiki/Workflow)). When happy we save the result in `euctrl-pru.github.io`.
