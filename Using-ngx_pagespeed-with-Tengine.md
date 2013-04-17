Tengine is an Nginx distribution that supports dynamically loaded modules.  You can add ngx_pagespeed to an existing Tengine install without recompiling Tengine.  To build `ngx_pagespeed.so` for Tengine, first install dependencies and check out ngx_pagespeed following the [standard build process](https://github.com/pagespeed/ngx_pagespeed#how-to-build).  Then:

```bash
# This might be /usr/local/tengine, depending on your configuration.
$ cd /path/to/tengine/sbin/
$ ./dso_tool --add-module=/path/to/ngx_pagespeed
```

This will prepare a dynamically loadable module out of ngx_pagespeed.  To check that it worked you can verify that `/path/to/tengine/modules/` contains an `ngx_pagespeed.so`.

You need to tell tengine to load this module.  Before continuing with [How to Use](https://github.com/pagespeed/ngx_pagespeed#how-to-use), add this to the top of your configuration:

    dso {
        load ngx_pagespeed.so;
    }