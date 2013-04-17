```bash
$ cd ngx_pagespeed
$ git checkout [release-branch-name]
$ git pull
$ cd ..
$ tar cvf ngx_pagespeed.[release-version].tar --exclude .git ngx_pagespeed
$ gzip ngx_pagespeed.[release-version].tar
$ # now you have ngx_pagespeed.[release-version].tar.gz
```
