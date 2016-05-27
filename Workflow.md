> [Wiki](Home) ▸ **Workflow**


# Principles #
We use a [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow): it is *simple* and it is *working* in real life.

For more complicated productions, release-like, we could adopt [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (see also "[A successfull Git brancing model][branchmodel]"... or [Intro to GitHub Flow](https://guides.github.com/introduction/flow/) and [this blog](http://scottchacon.com/2011/08/31/github-flow.html))

## Organization of the repositories ##

We have two repositories:

1. `website`: where we define the structure and content of the site. To do so we use the ([Jekyll](http://jekyllrb.com/)) framework. 
2. `euctrl-pru.github.io`: where the statically generated (from the Jekyll repo above) site is version controlled.
   <br>GitHub provides a service whereby a specially named repository is published on the Internet (see [GitHub Pages](https://pages.github.com/))


## Workflows

[[blob/master/images/workflow.png]]

* [[implement a new feature|Contributor Workflow]]
 
  1. [[The integrator will integrate|Integrator Workflow]]
  
  1. [[The Publisher will publish|Publisher Workflow]]

* check http://euctrl-pru.github.io (after some 10 minutes or so)



[githubflow]: https://guides.github.com/introduction/flow/ "Understanding the GitHub Flow"
[githubflowblog]: http://scottchacon.com/2011/08/31/github-flow.html "GitHub flow (blog)"
[branchmodel]: http://nvie.com/posts/a-successful-git-branching-model/ "A successful Git branching model"



