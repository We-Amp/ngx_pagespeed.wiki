Code should follow the [Google style guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml).

The code on the `master` branch should always build, pass tests (once we have them), and be a jumping off point for anyone else working on ngx_pagespeed.

All code changes need to be reviewed by someone else, ideally including someone at a different site.  Work on a change in a branch labeled `yourname-description` (ex: `jefftk-blocking-rewrite`) and push often so that other people can see what you're doing. When you have something ready to merge to `master` create a [pull request](https://help.github.com/articles/using-pull-requests) and notify [ngx-pagespeed-discuss](https://groups.google.com/forum/#!forum/mod-pagespeed-discuss) so we can all look at it.  After approval someone with commit access will squash the branch into a single commit and merge it into `master`.

Before we can accept a patch from someone Google needs to have an [individual](http://code.google.com/legal/individual-cla-v1.0.html) or [corporate](http://code.google.com/legal/corporate-cla-v1.0.html) contributor license agreement (CLA) on file for them.