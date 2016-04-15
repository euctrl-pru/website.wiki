> [Wiki](Home) ▸ **Rationale**

PRU website (source and deployment) is based on the following principles:

* usefulness of version control (for own safety and collaboration)
* use static generated site (do we really need any web server?)
* use of open source

We then decided to:

* use [Jekyll](https://jekyllrb.com/) as static site generator.
  (And make use of the vast amount of plugins that help to ease site production or
  make a site nicer and/or more useful.
  For example [jekyll-scholar](https://github.com/inukshuk/jekyll-scholar) for bibliography
  or [jekyll-assets](https://github.com/jekyll/jekyll-assets) for assets management)
* host on [github](github.com)
  - one repository for the source, https://github.com/euctrl-pru/website
  - one repository for the generated site, https://github.com/euctrl-pru/euctrl-pru.github.io
  - other repositories for things like common development environment settings, js libraries, ...
* use [Travis CI](https://travis-ci.org/) to build release commits and publish releases.


## Rationale ##

1. Openess of our site even for our stakeholders
1. No need to go thru lengthy buying process
1. No expenses
1. Version control (yes!): we know what is out, who did push/change it (and why, probably).
1. github, Travis, Google Docs are reliable enough for our needs (and probably more
   than what we could ask internally)


## Advantages ##

* Git is very flexible, see this [tutorial](http://gitolite.com/gcs.html).
* GitHub tools are easy to use
* GitHub does [something similar](https://github.com/blog/1939-how-github-uses-github-to-document-github)


## Drawbacks ##

* Social: there is on-going effort to use a public sharepoint
* Technical: will people be able to make the shift to version control?
