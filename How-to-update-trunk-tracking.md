1. Check out mod_pagespeed trunk and [build it from source](https://developers.google.com/speed/pagespeed/module/build_mod_pagespeed_from_source):
   ```
   $ mkdir mod_pagespeed
   $ cd mod_pagespeed
   $ gclient config http://modpagespeed.googlecode.com/svn/trunk/src
   $ gclient sync --force --jobs=1
   $ cd src/
   $ make AR.host="$PWD/build/wrappers/ar.sh" \
          AR.target="$PWD/build/wrappers/ar.sh" \
          BUILDTYPE=Debug \
          mod_pagespeed_test pagespeed_automatic_test
   ```
2. Build the pagespeed optimization library:
   ```
   $ cd net/instaweb/automatic
   $ make CXXFLAGS="-DSERF_HTTPS_FETCHING=0" \
          BUILDTYPE=Debug \
          AR.host="$PWD/../../../build/wrappers/ar.sh" \
          AR.target="$PWD/../../../build/wrappers/ar.sh" \
          all
   ```
3. Check out ngx_pagespeed:
   ```
   $ git clone https://github.com/pagespeed/ngx_pagespeed.git
   $ git checkout -b yourname-trunk-tracking
   ```
4. Checkout ngx_cache_purge (required for testing):
   ```
   $ git clone https://github.com/FRiCKLE/ngx_cache_purge.git
   ```
5. Figure what svn revision trunk-tracking was last updated against:
   ```
   $ git log # look for a comment like `trunk-tracking: update from r3677 to r3696`
   ```
6. Download out nginx trunk:
   ```
   $ wget http://hg.nginx.org/nginx/archive/tip.zip
   $ unzip tip.zip
   $ mv nginx-[somehash]/ nginx-trunk
   ```

   We're using nginx trunk so we don't repeat [Issue 578](https://github.com/pagespeed/ngx_pagespeed/issues/578) which was caused by us not compiling against a new nginx release.

7. Look through the changes to mod_pagespeed since the svn revision you looked up in step 5.  The [list of changes](https://code.google.com/p/modpagespeed/source/list) is useful here.  You don't need to look at every change, mostly just the ones touching the `apache/` and `install/` directories.  Port these changes.  Changes to `apache/system_test.sh` need to get copied into `test/nginx_system_test.sh`.

8. Build ngx_pagespeed:
   ```
   $ cd /path/to/nginx-trunk
   $ MOD_PAGESPEED_DIR="/path/to/mod_pagespeed/src" auto/configure \
       --add-module="/path/to/ngx_pagespeed" \
       --prefix="/path/to/ngx_pagespeed_testing" \
       --add-module="/path/to/ngx_cache_purge" \
       --with-debug
   $ make && make install
   ```

   Note that this is `auto/configure` not the usual `./configure`.
9. Once it's building, run tests:
   ```
   $ cd /path/to/ngx_pagespeed
   $ RUN_TESTS=true \
     USE_VALGRIND=false \
     test/run_tests.sh 8050 8051 \
       /path/to/mod_pagespeed/
       /path/to/ngx_pagespeed_testing/sbin/nginx
   ```
10. Once it's passing tests, repeat step 9 with `USE_VALGRIND=true`.

11. Repeat steps 9 and 10 with `TEST_NATIVE_FETCHER=true TEST_SERF_FETCHER=false`.

12. Commit your change as `trunk-tracking: update from rNNNN to rNNNN` and push to github.  Then send a pull request to merge it to `trunk-tracking` (not `master`, which is the default).  For an example, see [#597](https://github.com/pagespeed/ngx_pagespeed/pull/597).