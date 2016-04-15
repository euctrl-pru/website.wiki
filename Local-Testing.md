> [Wiki](Home) ▸ [[Contributor Workflow]] ▸ **Local Testing**

Within your branch:

```shell
(es-fix-it) $ bundle exec jekyll serve --config _config.yml,_config_dev.yml
```

The two config files are concatenated and the second one, `_config_dev.yml`, overwrites the `url:` and `baseurl:` properties from the first one, `_config.yml` so your site can be tested at <http://localhost:4000>.

**Note**: your `_site` will have urls pointing to `localhost`. This is not to be published!


## Test URLs

```shell
(es-fix-it) $ htmlproof ./_site/
```
