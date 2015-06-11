
* clone the repo (and the submodule [pointing to the repo for the generated site])

   ```bash
   $ cd <the directory/folder where I like to work>
   $ git clone --recursive https://github.com/euctrl-pru/website.git
   ```

* config the site url to `localhost` in `_config.yml` (needed to be able to test locally)
   
   Change from
   
   ```yml
   url: "https://euctrl-pru.github.io" # the base hostname & protocol for your site
   # url: http://localhost:4000
   ```

   to

   ```yml
   # url: "https://euctrl-pru.github.io" # the base hostname & protocol for your site
   url: http://localhost:4000
 