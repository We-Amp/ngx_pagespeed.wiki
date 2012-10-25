# Status of ngx_pagespeed
_What needs doing?_

The goal is feature parity with mod_pagespeed.  What else do we need to do to get there?

## asynchronous rewriting
As of 2012-10-25 the master branch has a rewriter that blocks the main nginx event loop while the jefftk-async-rewrite branch has a start at an async version.  The async version doesn't work yet, and even after it does there are many TODOs that will need fixing.

## fetching
As of 2012-10-25 all branches are using WgetUrlFetcher for background resource fetches.  This lets us keep working but it has many drawbacks including running `wget` in a separate process for every fetch and not supporting parallel fetches.  Junmin is going to be working on implementing a `UrlAsyncFetcher` that uses nginx's event api.

We had discussed importing the APR-based [serf](http://code.google.com/p/serf/) fetcher that we use in mod_pagespeed, but aside from adding a dependency on APR serf runs its own event loop in a thread and if we can use just the main nginx event loop that would be better.

## caching
## testing
### feature testing
### load testing
## configuration
