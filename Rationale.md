> [Wiki](Home) ▸ **Rationale**

* version control
* use static generated site (do we rally need any web server?)
* host on github
* use jekyll but without generating on github (i.e. pregenerate and push on github.io repository)
* use [webhooks](https://developer.github.com/webhooks/) to publish.
* references now in wiki pages but could be put in ref.bib (hence using BibTeX, yay!) (this is possible if we use [pandoc](http://johnmacfarlane.net/pandoc/) to generate HTML for the site)

## Rationale ##
1. No need to go thru lengthy buying process
1. No expenses
1. Version control (yes!): we know what is out, who did push/change it (and why probably).
1. github is reliable enough for our needs

## Advantages ##
* Git is very flexible, see this [tutorial](http://gitolite.com/gcs.html).
* GitHub tools are easy to use
* GitHub does [something similar](https://github.com/blog/1939-how-github-uses-github-to-document-github)

## Drawbacks ##
* Social: there is on-going effort to use a public sharepoint
* Technical: will people be able to make the shift to version control?
