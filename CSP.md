The CSP policy is mostly [implemented here](https://github.com/GoogleChrome/web.dev/blob/a6b353bdaa36fc281f72b71df3c5fb73bca0729e/src/site/_includes/partials/head.njk#L45-L90).

The general idea is:

* any script that is loaded or run on the site is passed through a `cspHash` filter
* that filter eventually writes out [to a file](https://github.com/GoogleChrome/web.dev/blob/fc0aec3bd0a0f02f35eb0938020499f917ae409d/.eleventy.js#L265-L273)
* which is read and combined with the generated "firebase.json" file
* Firebase eventually sends back [the right headers](https://github.com/GoogleChrome/web.dev/blob/a6b353bdaa36fc281f72b71df3c5fb73bca0729e/firebase-config.js#L22-L32)
    * these are sent in response to _all_ requests, not just on a page that uses that particular script (this'd be hard to work out anyway)

Browsers will see that list of CSP hashes and know that those specific scripts are safe.