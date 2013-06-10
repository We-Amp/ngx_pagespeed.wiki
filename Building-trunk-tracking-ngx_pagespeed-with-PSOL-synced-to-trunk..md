Most people will be fine using the binary distribution of PSOL to build ngx_pagespeed [the standard way](https://github.com/pagespeed/ngx_pagespeed#how-to-build) or [building PSOL from source synced to the tagged version] (https://github.com/pagespeed/ngx_pagespeed/wiki/Building-PSOL-From-Source) but if you want to use the latest PSOL source and build ngx_pagespeed against this source, you need to follow these instructions.

First build mod_pagespeed at the trunk revision that ngx_pagespeed trunk-tracking has been updated to work with. You can see [the commit history] (https://github.com/pagespeed/ngx_pagespeed/commits/trunk-tracking) of the trunk-tracking branch to find the latest PSOL revision that the branch has been updated to work with. This is usually mentioned in the pull request's description.

```bash
$ mkdir -p ~/bin
$ cd ~/bin
$ svn co http://src.chromium.org/svn/trunk/tools/depot_tools
$ export PATH=$PATH:~/bin/depot_tools
$ mkdir ~/mod_pagespeed
$ cd ~/mod_pagespeed
$ gclient config http://modpagespeed.googlecode.com/svn/trunk/src
$ gclient sync --force --jobs=1
$ cd src/
$ svn up -r3121
$ gclient runhooks
$ make AR.host="$PWD/build/wrappers/ar.sh" \
       AR.target="$PWD/build/wrappers/ar.sh" \
       BUILDTYPE=Release \
       mod_pagespeed_test pagespeed_automatic_test
```

(See [mod_pagespeed: build from
source](https://developers.google.com/speed/docs/mod_pagespeed/build_from_source\
) if
you run into trouble, or ask for help on the mailing list.)

Then build the pagespeed optimization library:

```bash
$ cd ~/mod_pagespeed/src/net/instaweb/automatic
$ make CXXFLAGS="-DSERF_HTTPS_FETCHING=0" \
       AR.host="$PWD/../../../build/wrappers/ar.sh" \
       AR.target="$PWD/../../../build/wrappers/ar.sh" \
       all
```

While `make all` will always report an error, as long as it creates
`pagespeed_automatic.a` you have what you need.

Check out ngx_pagespeed:

```bash
$ cd ~
$ git clone https://github.com/pagespeed/ngx_pagespeed.git
```

Download and build nginx:

```bash
$ cd ~
$ # check http://nginx.org/en/download.html for the latest version
$ wget http://nginx.org/download/nginx-1.4.1.tar.gz
$ tar -xvzf nginx-1.4.1.tar.gz
$ cd nginx-1.4.1/
$ MOD_PAGESPEED_DIR="$HOME/mod_pagespeed/src" ./configure \
    --add-module=$HOME/ngx_pagespeed
$ make install
```

This assumes you put everything in your home directory; if not, change paths
appropriately.  All paths need to be absolute.

For a debug build, remove the `BUILDTYPE=Release` option when running `make
mod_pagespeed_test pagespeed_automatic_test` and add the flag `--with-debug` to
`./configure --add-module=...`.

If you're testing this and don't want to install this as root, which is a good
idea, you can use `--prefix`, as in `./configure
--add-module=... --prefix=$HOME/nginx` and then nginx will install to a single
directory inside your home directory.