The CSP policy is mostly [implemented here](https://github.com/GoogleChrome/web.dev/blob/a6b353bdaa36fc281f72b71df3c5fb73bca0729e/src/site/_includes/partials/head.njk#L45-L90).
This section inlines a number of built-in scripts as well as any `inlineScripts` found in a page's front matter.

## Detailed Design

1. Any script that is run inlined on the site's HTML is passed through a `cspHash` filter
1. That filter eventually writes out [to a file](https://github.com/GoogleChrome/web.dev/blob/fc0aec3bd0a0f02f35eb0938020499f917ae409d/.eleventy.js#L265-L273)
1. That file is [read and combined](https://github.com/GoogleChrome/web.dev/blob/a6b353bdaa36fc281f72b71df3c5fb73bca0729e/firebase-config.js#L22-L32) as part of generating the "firebase.json" config file
1. Firebase will send back those headers in response to _any_ request (not just for the specific page which uses a single script) to web.dev. 
1. Browsers will see that list of CSP hashes and know that those specific scripts are safe.

## External Scripts

We set the CSP "strict-dynamic" keyword which allows external scripts included by an authorized script to run.
[See MDN for more information](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src#sources).

These are scripts indicated by `pageScripts` in a page's front matter.

Specficically this means that those `pageScripts` do not need to be hashed.