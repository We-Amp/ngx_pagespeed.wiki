When a new version of mod_pagespeed is released with a new version of PSOL we want to make a corresponding release.  Process:

1. Check out `trunk-tracking`
2. `git checkout -b release-VERSION-beta`
3. `git grep OLDVERSION` and replace all the usages.  So I did `git grep 1.6.29.7` and changed all to `1.7.30.1`.  Commit this with a message like `release: version 1.6.29.7 -> 1.7.30.1`.
4. `git checkout -b USERNAME-prepare-release-VERSION-beta`
5. Make whatever changes you need to get it to build against `http://modpagespeed.googlecode.com/svn/tags/VERSION/src` and send those out for review as a pull request against `release-VERSION-beta`
6. When those are merged and pushed github will automatically generate   https://github.com/pagespeed/ngx_pagespeed/archive/release-VERSION-beta.zip
7. Follow the build instructions from a user's perspective to make sure everything works.  Then follow them on ngxpagespeed.com.
8. `git checkout release-VERSION-beta`
9. `git tag -a vVERSION-beta -m "Release VERSION beta" && git push origin vVERSION-beta`
10. You're ready to announce the release!

If you're doing a point release, that is a release based off of another release, like "1.7.30.2" based on "1.7.30.1" the steps are a slightly different:

1. Check out release-PREV-VERSION-beta (If making 1.7.30.8 the `PREV-VERSION` would be 1.7.30.7.)
2. Follow all the steps above, starting with step 2.

The easiest place to go wrong in this process is if the binaries for the PSOL release aren't generated properly.  Step 7 is supposed to catch this.