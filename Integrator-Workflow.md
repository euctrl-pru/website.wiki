> [Wiki](Home) ▸ **Integrator Workflow**

Your team has decided to give an ok to integrate a pull request (PR) in `master`, you are given the task to merge it.

# Precondition
You have already cloned the repo, see [[Workflow Initialization|Workflow Initialization]].

Your `master` branch is up-to-date
   ```bash
   (master) $ git pull
   ```

# Steps

1. PR or fix branch can be [merged via the web browser](https://help.github.com/articles/merging-a-pull-request/) or the command line:

   ```bash
   (website/master) $ git merge es-fix-it
   ```
2. if there are no conflicts you are done, otherwise call for help

1. If all is ok, tag it as a release or a bug-fix

   ```bash
   # tag latest commit as a bug fix, i.e. 2.3 is a release while 2.3.x is an x fix between two releases
   (website/master) $ git tag -a v2.3.2 -m "update XYZZY."
   ```
