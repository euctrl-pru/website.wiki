> [Wiki](Home) ▸ **Contributor Workflow**


# Precondition
You have already cloned the repo and created the feature branch, see [[Workflow Initialization|Workflow Initialization]].

Create a feature branch (**convention**: prefix it with your initials, i.e. `es-` [when not contributing to a release branch]):

```shell
(master) $ git checkout -b es-fix-it
(es-fix-it) $
```

or track and work on the release branch

```shell
(master) $ git checkout -b 201510-release
(201510-release) $
```

# Steps
## Development
1. implement your feature, one step at a time, one small digestible chunk at a time.
1. [[test locally|Local Testing]], i.e. generate the site and see that your feature is ok (and the rest has not been broken!)

   ```shell
   (es-fix-it) $ jekyll build --config _config.yml,_config_dev.yml
   ```

The two config files are concatenated and the second one, `_config_dev.yml`, overwrites the `url:` and `baseurl:` properties from the first one, `_config.yml` so your site can be tested at <http://localhost:4000>.

1. commit the changes with a [meaningful message](http://stackoverflow.com/a/43631/963575).

   ```shell
   (es-fix-it) $ git add this_file_that_i_changed.md
   (es-fix-it) $ git commit -m "improved algorithm description of xyzzy"
   ```

   **Tip**: one chunk == one commit (once you have tested it).

   **Please** do not commit `Gemfile`,`Gemfile.lock`,`_site/`

1. eventually go on with other little chunks
1. finally commit

   ```shell
   (es-fix-it) $ git commit -m "implemented algorithm xyzzy and relevant docs"
   ```


## Collaboration
You now either think things are tidy and ok and/or would like to share what you have done and see how to get to a pull request.

1. push your work done till now to the central repo:

   ```bash
   (es-fix-it) $ git push -u origin es-fix-it
   ```

   Your feature branch `es-fix-it` is now centrally visible to all and not just sitting on your computer.

1. create a pull request either via [the browser](https://help.github.com/articles/creating-a-pull-request/) or [hub](https://hub.github.com/)

   ```bash
   (es-fix-it) $ hub pull-request -m 'described all data type and source: be the metadata help you!'
   ```

1. you could [ask for feedback/support](https://help.github.com/articles/using-pull-requests/#pull-request-discussion) or your teammates could [review your changes](https://help.github.com/articles/using-pull-requests/#reviewing-proposed-changes)

1. a teammate suggests some changes
1. you see his point and perform some more adjustments in your branch `es-fix-it`
1. you `commit` them and `push` to the central repo (the `commit`s will stack up in the PR thread):

   ```bash
   (es-fix-it) $ git commit -m 'added range for INFLATION as suggested by @xyzzy'
   (es-fix-it) $ git push
   ```
