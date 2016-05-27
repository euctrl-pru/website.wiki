> [Wiki](Home) ▸ **Publisher Workflow**

The fact of pushing a tagged commit to `master` will trigger the publication of
the website via TravisCI.

The logic for deciding when to publish is implemented by the `prod:deploy` task
in [Rakefile](/blob/master/Rakefile).

![Publication via TravisCI](images/ci.png)
