1. Make a directory to do work in:
   ```
   $ WORKDIR="$HOME/update-nginx"
   $ mkdir "$WORKDIR"
   $ mkdir "$WORKDIR/testing"
   ```
   Note: `$WORKDIR` needs to be a full path, starting with `/`, or else nginx's `make` will complain.

2. Check out mod_pagespeed trunk and [build it from source](https://developers.google.com/speed/pagespeed/module/build_mod_pagespeed_from_source):
   ```
   $ cd "$WORKDIR"
   $ mkdir mod_pagespeed
   $ cd mod_pagespeed
   $ gclient config https://modpagespeed.googlecode.com/svn/trunk/src
   $ gclient sync --force --jobs=1
   $ cd src/
   $ make AR.host="$PWD/build/wrappers/ar.sh" \
          AR.target="$PWD/build/wrappers/ar.sh" \
          BUILDTYPE=Debug \
          mod_pagespeed_test pagespeed_automatic_test
   ```

3. Build the pagespeed optimization library:
   ```
   $ cd "$WORKDIR/mod_pagespeed/src/net/instaweb/automatic"
   $ make BUILDTYPE=Debug \
          AR.host="$PWD/../../../build/wrappers/ar.sh" \
          AR.target="$PWD/../../../build/wrappers/ar.sh" \
          all
   ```

4. Check out ngx_pagespeed:
   ```
   $ cd "$WORKDIR"
   $ git clone git@github.com:pagespeed/ngx_pagespeed.git
   $ cd ngx_pagespeed
   $ git checkout trunk-tracking
   $ git checkout -b ${USER}-trunk-tracking
   ```

5. Checkout ngx_cache_purge (required for testing):
   ```
   $ cd "$WORKDIR"
   $ git clone https://github.com/FRiCKLE/ngx_cache_purge.git
   ```

6. Checkout ngx_set_misc (required for testing):
   ```
   $ cd "$WORKDIR"
   $ wget http://openresty.org/download/ngx_openresty-VERSION.tar.gz  # check http://openresty.org/#Download
   $ tar xzvf ngx_openresty-*.tar.gz
   $ cd ngx_openresty-*/
   $ ./configure --with-luajit
   $ make # no need to "make install"
   $ SET_MISC_MODULE=$(echo $WORKDIR/ngx_openresty-*/build/set-misc-nginx-module-*/)
   $ NGX_DEVEL_KIT=$(echo $WORKDIR/ngx_openresty-*/build/ngx_devel_kit-*/)
   ```

7. Figure what svn revision trunk-tracking was last updated against:
   ```
   $ cd "$WORKDIR/ngx_pagespeed"
   $ git log # look for a comment like `trunk-tracking: update from r3677 to r3696`
   ```

8. Download nginx trunk:
   ```
   $ cd "$WORKDIR"
   $ wget http://hg.nginx.org/nginx/archive/tip.zip
   $ unzip tip.zip
   $ mv nginx-????????????/ nginx-trunk
   ```

   We're using nginx trunk so we don't repeat [Issue 578](https://github.com/pagespeed/ngx_pagespeed/issues/578) which was caused by us not compiling against a new nginx release.

9. Look through the changes to mod_pagespeed since the svn revision you looked up in step 6.  The [list of changes](https://code.google.com/p/modpagespeed/source/list) is useful here.  You don't need to look at every change, mostly just the ones touching the `apache/` and `install/` directories.  Port these changes.  Changes to `apache/system_test.sh` need to get copied into `test/nginx_system_test.sh`. Changes in debug.conf.template go to `test/pagespeed_test.conf.template`.

10. Build ngx_pagespeed:
   ```
   $ cd "$WORKDIR/nginx-trunk"
   $ MOD_PAGESPEED_DIR="$WORKDIR/mod_pagespeed/src" auto/configure \
       --add-module="$WORKDIR/ngx_pagespeed" \
       --prefix="$WORKDIR/testing" \
       --add-module="$WORKDIR/ngx_cache_purge" \
       --add-module="$NGX_DEVEL_KIT" \
       --add-module="$SET_MISC_MODULE" \
       --with-debug
   $ make && make install
   ```

   Note that this is `auto/configure` not the usual `./configure`.

11. Once it's building, run tests:
   ```
   $ cd "$WORKDIR/ngx_pagespeed"
   $ php-cgi -b 127.0.0.1:9000 &
   $ RUN_TESTS=true \
     USE_VALGRIND=false \
     test/run_tests.sh 8050 8051 \
       "$WORKDIR/mod_pagespeed/" \
       "$WORKDIR/testing/sbin/nginx"
   ```

12. Once it's passing tests, repeat step 10 with `USE_VALGRIND=true`.

13. Repeat steps 11 and 12 with `TEST_NATIVE_FETCHER=true TEST_SERF_FETCHER=false`.

14. Commit your change as `trunk-tracking: update from rNNNN to rNNNN` and push to github.  Then send a pull request to merge it to `trunk-tracking` (not `master`, which is the default).  For an example, see [#597](https://github.com/pagespeed/ngx_pagespeed/pull/597).

15. After your pull request is merged to `trunk-tracking`, we need to merge `master` to `trunk-tracking`:
    ```
$ cd "$WORKDIR/ngx_pagespeed"
$ git checkout trunk-tracking
$ git pull
$ git checkout -b "${USER}-merge-master-to-tt"
$ git merge origin/master
    ```
    Then run the tests (steps 11, 12, 13) again, commit this as `trunk-tracking: merge in master`, and send in a pull request to merge your branch to `trunk-tracking`.