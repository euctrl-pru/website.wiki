# Precondition
You have already cloned the repo and created the feature brach, see [[Workflow Initialization|Workflow Initialization]].

Create a feature branch:

```shell
(master) $ git checkout -b es-my-nice-name-for-a-feature
```

# Steps
## Development
1. implement your feature, one step at a time, one small digestible chunk at a time.
1. [[test locally|Local Testing]], i.e. generate the site and see that your feature is ok (and the rest has not been broken!)
1. commit the changes with a [meaningful message](http://stackoverflow.com/a/43631/963575).

   **Please** do not commit `Gemfile`,`Gemfile.lock`,`_site/`
1. eventually go on with other little chunks
1. finally commit

## Collaboration
You now either think things are tidy and ok and/or would like to share what you have done and see how to get to a pull request.

1. push your work done till now to the central repo:

   ```bash
   $ git push -u origin es-my-nicely-meaningfully-named-feature-branch
   ```

1. the other people working on the project now see your branch. And you can ask for feedback, ...
1. You (and [some of] your teammates) are now happy and issue a pull request (via [hub](https://hub.github.com/) or via web interface):

   ```bash
   $ hub pull-request -m 'described all data type and source: be the metadata help you!'
   ```
1. a teammate suggests some changes
1. you see his point and perform some more adjustments in your branch `es-my-nicely-meaningfully-named-feature-branch`
1. you `commit` them and `push` to the central repo (the `commit`s will stack up in the PR thread):

   ```bash
   (in branch) $ git commit -m 'added range for INFLATION as suggested by @xyzzy'
   (in branch) $ git push
   ```

1. your teammates are all happy, the integrator and testers flag it ok and the PR can be merged:

   ```bash
   (in branch) $ git checkout master
   (master) $ git pull
   (master) $ git pull origin es-my-nicely-meaningfully-named-feature-branch
   (master) $ # ... git add + commit
   (master) $ git push
   ```