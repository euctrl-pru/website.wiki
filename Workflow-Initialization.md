> [Wiki](Home) ▸ **Workflow Initialization**


## Normal operations

* clone the repo (and the submodule [pointing to the repo for the generated site])

   ```bash
   $ cd <the directory/folder where I like to work>
   $ git clone --recursive https://github.com/euctrl-pru/website.git
   ```

* set the repo up and running

   ```bash
   $ cd website
   # install all the (development) tools we depend on
   $ npm install
   # make specific commands available to npm
   $ npm link
   ```



## Light cloning

Clone just latest version of a branch: the idea is to run a pre-production version in a web server locally, so no need of full repo history nor of the submodule `_site`

```bash
$ git clone --depth 1 --branch 201510-release https://github.com/euctrl-pru/website.git 201510-release
```
