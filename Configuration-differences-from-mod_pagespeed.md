## Fetcher

Often pagespeed needs to request urls referenced from other files in order to
optimize them.  To do this it uses a fetcher.  By default it uses the same
fetcher mod_pagespeed does, [serf](https://code.google.com/p/serf/), but it also
has an experimental fetcher that avoids the need for a separate thread by using
native nginx events.  In initial testing this fetcher is about 10% faster.  To
use it, put in your http block:

    pagespeed UseNativeFetcher on;
    resolver 8.8.8.8;

Your DNS resolver doesn't have to be <a
href="https://developers.google.com/speed/public-dns/">8.8.8.8</a>; any domain
name server your server has access to will work. If you don't specify a DNS
resolver, pagespeed will still work but will be limited to fetching only from IP
addresses.


## BeaconUrl

PageSpeed can use a beacon to track load times.  By default PageSpeed sends beacons to `/ngx_pagespeed_beacon` on your site, but you can change this:

    pagespeed BeaconUrl /path/to/beacon;

If you do, you also need to change the regexp above from `location ~ "^/ngx_pagespeed_beacon$" { }` to `location ~ "^/path/to/beacon$" { }`.

As with [ModPagespeedBeaconUrl](https://developers.google.com/speed/docs/mod_pagespeed/filter-instrumentation-add">ModPagespeedBeaconUrl) you can set your beacons to go to another site by specifying a full path:

    pagespeed BeaconUrl http://thirdpartyanalytics.example.com/my/beacon;
