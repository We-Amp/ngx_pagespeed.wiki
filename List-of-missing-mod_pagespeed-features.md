Most of mod_pagespeed's features work in nginx, but a few still need to be ported:

* In-Place Resource Optimization
  * [mod_pagespeed doc](https://developers.google.com/speed/docs/mod_pagespeed/system#ipro)
  * [issue #42](https://github.com/pagespeed/ngx_pagespeed/issues/42)
* DNS Prefetching
* Convert meta tags