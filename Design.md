_Accurate as of 2012-12-21_

Most of ngx_pagespeed is glue code, attaching PageSpeed to Nginx.  What's attached to what, and how does it work?

The two main places we interact with an Nginx request are in a body filter and a content handler.  In the body filter we pass html to PageSpeed for optimizing, while in the content handler we respond to requests for optimized PageSpeed resources (css, images, javascript).  An example might be helpful.

1. Nginx receives a request for `http://example.com`

        GET / HTTP/1.1
        Host: example.com

2. Nginx calls our content handler [1], which declines to handle the request because it's
   not for an optimized `.pagespeed.` resource.

3. Nginx continues trying other content handlers until it finds one that can handle the
   request.  This may be a `proxy_pass`, `fastcgi_pass`, a `try_files`, or anything else
   that the webmaster might have configured Nginx to use.

4. Whatever content handler Nginx selects will start streaming a response as a linked list
   of buffers ("buffer chain").

        ngx_chain_t in:
          ngx_buf_t* buf:
            u_char* start
            u_char* end
          ngx_chain_t* next

5. Nginx passes that chain of buffers through all registered body filters, which includes
   ours.  If this were not html being sent, our body filter would immediately pass the buffers
   on to the next registered body filter.

6. Our body filter will see one buffer chain at a time, but it might not be the whole file's
   worth.  For static files on disk it usually will be, but perhaps if we're proxying from an upstream
   that quickly dumps some layout html but takes much longer to generate personalized content.  Imagine
   the contents of the buffer chain on the first call to the body filter are:

        <html>
        <link rel="stylesheet" href="site.css">
        <script src="navbar.js">
        <script src="hover.js">

7. We pass this to PageSpeed via a ProxyFetch.  While PageSpeed is running in another thread,
   ProxyFetch handles all the thread-safety complexity here.

8. We need to give PageSpeed time to optimize this html, and it's running in a different thread,
   so we're not going to have output ready for Nginx immediately.  Instead we create a pipe and
   tell Nginx to watch the output end.  Once PageSpeed has some data ready it will be able to
   write a byte to the pipe and notify Nginx.
 
[1] As tracked in Issue #102, our content handler is not always called first.  This needs
    to be fixed, and this description assumes we've fixed it.