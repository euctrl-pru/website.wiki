> [Wiki](Home) ▸ **Publisher Workflow**

Your team decided to make the site available on the Internet.



* publish `_site` (the repo for the generated web site):

# Precondition

1. You have already cloned the `website` repo, see [[Workflow Initialization|Workflow Initialization]]

1. The patch or release branch has been merged into the `master` branch _AND_ the relevant tag has been issued. (see Integrator workflow)

1. Your `master` branch is up-to-date
   ```bash
   (master) $ git pull
   ```

# Steps
1. generate and test locally

1. generate for the internet

   ```bash
   (master) $ bundle exec jekyll build
   ```

1. publish the generated files to the relevant repo cloned in `../euctrl-pru.github.io`
   ```bash
   (website/master) $ cd ../euctrl-pru.github.io
   # bring it up to date
   (euctrl-pru.github.io/master) $ git pull
   # remove everything but the .git directory
   (euctrl-pru.github.io/master) $ rm -fr *
   # recursively copy all generated website files
   (euctrl-pru.github.io/master) $ cp -fR ../website/_site/* .
   # add all that has been generated as next to be published
   (master) $ git add --all . 
   (master) $ git commit -m "rebuilding site `date`"
   (master) $ git push origin master
   ```
