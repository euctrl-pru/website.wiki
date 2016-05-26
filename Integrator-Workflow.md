> [Wiki](Home) ▸ **Integrator Workflow**

Your team has decided to give an ok to integrate a pull request (PR) in `master`, you are given the task to merge it.

# Preconditions

1. You have already cloned the repo, see [[Workflow Initialization|Workflow Initialization]].

2. Your `master` branch is up-to-date
   ```bash
   (master) $ git pull
   ```

2. The release branch (i.e. `201605-release`) or fix (i.e. `201605-release-fixME`) has successfully been build by [TravisCI](https://travis-ci.org/euctrl-pru/website/builds) and has no merge conflicts

3. you configuration is such that tags will be pushed with commits (this is needed only once per machine):

   ```shell
   $ git config --global push.followTags true
   ```

# Steps

1. check which is the latest tag used for the relevant release, i.e. for 2016 (v2) May (5) release it could be v2.5.4 
1. **tag** the latest release/fix commit so that Travis CI will automatically trigger a deployment when you will merge:

   ```shell
   (website/master) $ git checkout 201605-release-fixIT
   (website/201605-release-fix05) $ git tag -af v2.5.5 -m "Fifth Fix for May 2016 Release"
   (website/201605-release-fix05) $ git push origin --follow-tags --set-upstream origin 201605-release-fixIT
   ```

1. PR or fix branch can be [merged via the web browser](https://help.github.com/articles/merging-a-pull-request/) or the command line:

   ```shell
   (website/201605-release-fix05) $ git checkout master
   (website/master) $ git merge 201605-release-fix05
   (website/master) $ git push
   ```
2. Check TraviCI and euctrl-pru.github.io branch

1. If all is ok, tag it as a release or a bug-fix

   ```bash
   # tag latest commit as a bug fix, i.e. 2.3 is a release while 2.3.x is an x fix between two releases
   (website/master) $ git tag -a v2.3.2 -m "update XYZZY."
   ```
