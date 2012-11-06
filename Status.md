Summary: not yet functional or ready for any use beyond development work.

# Status of ngx_pagespeed
_What needs doing?_

The goal is feature parity with mod_pagespeed.  What else do we need to do to get there?

## fetching
_2012-11-02:_ All branches are using WgetUrlFetcher for background resource fetches.  This lets us keep working but it has many drawbacks including running `wget` in a separate process for every fetch and not supporting parallel fetches.  Junmin is going to be working on implementing a [`UrlAsyncFetcher`](http://modpagespeed.com/psol/classnet__instaweb_1_1UrlAsyncFetcher.html) that uses nginx's event api.

We had discussed importing the APR-based [serf](http://code.google.com/p/serf/) fetcher that we use in mod_pagespeed, but aside from adding a dependency on APR serf runs its own event loop in a thread and if we can use just the main nginx event loop that would be better.

People: junmin

## headers
Headers are passed through into pagespeed properly now, but they're not passed out again.  The code currently prints "Would set header X" for each one, but setting them right requires handling nginx's table structures.

## locking
In `ngx_base_fetch` we have `Lock()` and `Unlock()` which don't do anything except print "Would lock/unlock".  Without locks we're open to race conditions.

## caching
_2012-11-06:_ All branches are using just the `LRUCache`.  We definitely need the `FileCache` and would also like to get some sort of memcache set up.  Which memcache client library to use is still an open question.  Is there one already integrated into nginx?  Support for redis could also be good, though I understand that if we speak the memcache protocol we'll also work with redis.

People: otto

## testing
_2012-11-06:_ We have the generic pagespeed system test running, but it fails pretty early because we don't yet handle headers properly.

### unit testing
_2012-11-02:_ We still need to figure out how we're going to run unit tests on nginx code.

### integration testing
_2012-11-06:_ [`system_test.sh`](http://code.google.com/p/modpagespeed/source/browse/trunk/src/install/system_test.sh) runs but fails early.  [`apache_system_test.sh`](http://code.google.com/p/modpagespeed/source/browse/trunk/src/install/apache_system_test.sh) will need porting.

People: jefftk

### load testing
_2012-11-02:_ Google [needs to](http://code.google.com/p/modpagespeed/issues/detail?id=539) open source the mod_pagespeed load testing setup.  It may need some modification to work with ngx_pagespeed.  Once we have something that works at all it would be good to get a sense of how much work we need to get to (and beyond!) the performance level of mod_pagespeed on Apache.

## configuration
_2012-11-02:_ We want as little configuration as possible to be nginx specific.  Which means ideally we have only a single configuration option, which can be repeated and passes a string through to RewriteOptions for parsing.  This is not how mod_pagespeed does things, but we wish we'd written it that way and may switch to it.