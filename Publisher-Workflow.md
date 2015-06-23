Your team decided to make the site available on the Internet.



* publish `_site` (the repo for the generated web site):

# Precondition
You have already cloned the repo, see [[Workflow Initialization|Workflow Initialization]].

Your `master` branch is up-to-date
   ```bash
   (master) $ git pull
   ```

# Steps
1. generate and test locally
1. eventually upgrade the tools

   ```bash
   (master) $ bundler update
   (master) $ git add Gemfile.lock
   ```

1. generate for the internet

   ```bash
   (master) $ jekyll build
   ```

1. publish the generated files to the relevant repo (and GitHub Pages will automatically serve it)
   ```bash
   (master) $ cd _site
   (master) $ git add . # add all that has been generated
   (master) $ git commit -m "rebuilding site `date`"
   (master) $ git push origin HEAD:master
   ```

* commit and push your changes in repo `website` (the source repo for the generated web site)

   ```bash
   (master) $ cd .. if you were still in `_site` ;-)
   $ git add _site
   $ git commit -m "updated _site with newest bells and whistles; ..."
   $ git push
   ```