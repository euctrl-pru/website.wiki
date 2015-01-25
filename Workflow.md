## In principle ##
It would be best to practice [GitHub flow][githubflow] (also [here][githubflowblog]): it is *simple* and it is *working* in real life.

For more complicated productions, release like, a possibility could be "[A successfull Git brancing model][branchmodel]"...

## (Basic) Step by step ##
* clone this repo (and the submodule [pointing to the repo for the generated site])

   ```bash
   $ git clone --recursive <repo>
   ```
* (change `url` in `_config.yml` to point to `localhost`)
* add/update a page/post, see [Posting/Editing][editsite]
* if you need need to edit the `reference.md` do it via `generate_reference.sh`, and then

   ```bash
   $ source ./generate_reference.sh > references.md
   ```

* test it locally via `jekyll build` and `jekyll serve`
* (**BEFORE PUBLISHING**: change `url` in `_config.yml` to point to `euctrl-pru.github.io` and regenerate the site via `jekyll build`)
* publish `_site` (the repo for the generated web site):

   ```bash
   $ cd _site
   $ git add . # add all that has been generated
   $ git commit -m "rebuilding site `date`"
   $ git push origin HEAD:master
   ```

* commit and push your changes in repo `website` (the source repo for the generated web site)

   ```bash
   # cd .. if you are still in _site ;-)
   $ git add _site _config.yml <whatever else>
   $ git commit -m "updated _site with newest bells and whistles; ..."
   $ git push
   ```

* check http://euctrl-pru.github.io (after some 10 minutes or so)

[githubflow]: https://guides.github.com/introduction/flow/ "Understanding the GitHub Flow"
[githubflowblog]: http://scottchacon.com/2011/08/31/github-flow.html "GitHub flow (blog)"
[branchmodel]: http://nvie.com/posts/a-successful-git-branching-model/ "A successful Git branching model"