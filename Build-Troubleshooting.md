If `make` fails with `unknown type name ‘off64_t’` or `undefined reference to __sync_add_and_fetch_4`,
add `--with-cc-opt='-DLINUX=2 -D_REENTRANT -D_LARGEFILE64_SOURCE -march=i686 -pthread'`
to `./configure` and try to `make` again.

If `configure` fails with `checking for psol ... not found`, open `objs/autoconf.err` and search for `psol`.  There should be an error message there.

Please paste your error message a [new bug](https://github.com/pagespeed/ngx_pagespeed/issues/new) and we'll have a look at it.
