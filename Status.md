Summary: not yet functional or ready for any use beyond development work.

# Status of ngx_pagespeed
_What needs doing?_

The goal is feature parity with mod_pagespeed.  What else do we need to do to get there?

## asynchronous rewriting
_2012-10-25:_ The master branch has a rewriter that blocks the main nginx event loop while the jefftk-async-rewrite branch has a start at an async version.  The async version doesn't work yet, and even after it does there are many TODOs that will need fixing.

People: jefftk, weibinyao

## fetching
_2012-10-25:_ All branches are using WgetUrlFetcher for background resource fetches.  This lets us keep working but it has many drawbacks including running `wget` in a separate process for every fetch and not supporting parallel fetches.  Junmin is going to be working on implementing a [`UrlAsyncFetcher`](http://modpagespeed.com/psol/classnet__instaweb_1_1UrlAsyncFetcher.html) that uses nginx's event api.

We had discussed importing the APR-based [serf](http://code.google.com/p/serf/) fetcher that we use in mod_pagespeed, but aside from adding a dependency on APR serf runs its own event loop in a thread and if we can use just the main nginx event loop that would be better.

People: junmin

## caching
_2012-10-25:_ All branches are using just the `LRUCache`.  We definitely need the `FileCache` and would also like to get some sort of memcache set up.  Which memcache client library to use is still an open question.  Is there one already integrated into nginx?  Support for redis could also be good, though I understand that if we speak the memcache protocol we'll also work with redis.

## testing
_2012-05-25:_ We have no testing, but there are tests we should be able to port from mod_pagespeed.

### unit testing
_2012-10-25:_ We still need to figure out how we're going to run unit tests on nginx code.

### integration testing
_2012-10-25:_ [`system_test.sh`](http://code.google.com/p/modpagespeed/source/browse/trunk/src/install/system_test.sh) should work for ngx_pagespeed without changes.  [`apache_system_test.sh`](http://code.google.com/p/modpagespeed/source/browse/trunk/src/install/apache_system_test.sh) will need porting.

### load testing
_2012-10-25:_ Google [needs to](http://code.google.com/p/modpagespeed/issues/detail?id=539) open source the mod_pagespeed load testing setup.  It may need some modification to work with ngx_pagespeed.  Once we have something that works at all it would be good to get a sense of how much work we need to get to (and beyond!) the performance level of mod_pagespeed on Apache.

## configuration
_2012-10-25:_ We want as little configuration as possible to be nginx specific.  Which means ideally we have only a single configuration option, which can be repeated and passes a string through to RewriteOptions for parsing.  This is not how mod_pagespeed does things, but we wish we'd written it that way and may switch to it.