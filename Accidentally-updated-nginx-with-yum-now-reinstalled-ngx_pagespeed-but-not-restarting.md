Hi There,

I've accidentally installed a newer version of nginx with yum update. To reinstall pagespeed I just redid the normal installation as in the readme https://github.com/pagespeed/ngx_pagespeed#readme .
When I want to restart nginx I get an error nginx: [emerg] unknown directive "pagespeed" .
Also nginx -V gives no pagespeed module. However my sites are still running nginx (I can see it from the header info).

Any clues what is wrong or what I'm missing?

Cheers,
Adnan