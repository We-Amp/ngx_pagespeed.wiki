## Missing mod_pagespeed Features

Most of mod_pagespeed's features work in nginx, but a few still need to be ported:

* In-Place Resource Optimization
  * [mod_pagespeed doc](https://developers.google.com/speed/docs/mod_pagespeed/system#ipro)
  * [Issue #42](https://github.com/pagespeed/ngx_pagespeed/issues/42)
* Insert DNS Prefetch Requests
  * [mod_pagespeed doc](https://developers.google.com/speed/docs/mod_pagespeed/filter-insert-dns-prefetch)
  * The root issue is that ngx_pagespeed doesn't have the property cache yet: [Issue #43]
    (https://github.com/pagespeed/ngx_pagespeed/issues/43).
* Convert Meta Tags
  * [mod_pagespeed doc](https://developers.google.com/speed/docs/mod_pagespeed/filter-convert-meta-tags)
  * [Issue #56](https://github.com/pagespeed/ngx_pagespeed/issues/56)
  * The root issue is that ngx_pagespeed can't yet set html headers based on the html body:
    [Issue #148](https://github.com/pagespeed/ngx_pagespeed/issues/148).
* Automatically Enable Gzip Compression
  * As a workaround you can manually add to your config:
    ```
    # set up gzip                                                                  
    gzip  on;
    gzip_vary on;
    # Turn on gzip for all content types that should benefit from it.              
    gzip_types application/ecmascript;
    gzip_types application/javascript;
    gzip_types application/json;
    gzip_types application/pdf;
    gzip_types application/postscript;
    gzip_types application/x-javascript;
    gzip_types image/svg+xml;
    gzip_types text/css;
    gzip_types text/csv;
    # "gzip_types text/html" is assumed.                                           
    gzip_types text/javascript;
    gzip_types text/plain;
    gzip_types text/xml;
    
    gzip_http_version 1.0;
    ```
  * [Issue #238](https://github.com/pagespeed/ngx_pagespeed/issues/238)
* FetchProxy
  * Undocumented feature used for testing.
  * [Issue #247](https://github.com/pagespeed/ngx_pagespeed/pull/247)