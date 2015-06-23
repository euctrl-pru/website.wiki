# Precondition
You have already cloned the repo and created the feature brach, see [[Workflow Initialization|Workflow Initialization]].

## (Basic) Step by step ##
* [[set your local repo up|Workflow Initialization]]

   ```bash
   $ git clone --recursive <remote repo> [<local repo name>]
   ```

* [[implement a new feature|Contributor Workflow]]
  **Note**:if you need need to edit the `reference.md` do it via `generate_reference.sh`, and then

   ```bash
   $ source ./generate_reference.sh > references.md
   ```

1. [[The integrator will integrate|Integrator Workflow]]

1. [[The Publisher will publish|Publisher Workflow]]

* check http://euctrl-pru.github.io (after some 10 minutes or so)


# Principles #
To start I would use a [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow): it is *simple* and it is *working* in real life.

For more complicated productions, release-like, we could adopt [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (see also "[A successfull Git brancing model][branchmodel]"...or [Intro to GitHub Flow](https://guides.github.com/introduction/flow/) and [this blog](http://scottchacon.com/2011/08/31/github-flow.html))

## Organization of the repositories ##
We have two repositories:

1. `website`: where the ([Jekyll](http://jekyllrb.com/)) sorces reside
2. `euctrl-pru.github.io`: where the statically generated site is version controlled and served by [GitHub](http://github.com) (see [GitHub Pages](https://pages.github.com/))


[githubflow]: https://guides.github.com/introduction/flow/ "Understanding the GitHub Flow"
[githubflowblog]: http://scottchacon.com/2011/08/31/github-flow.html "GitHub flow (blog)"
[branchmodel]: http://nvie.com/posts/a-successful-git-branching-model/ "A successful Git branching model"