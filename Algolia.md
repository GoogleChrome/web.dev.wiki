Algolia provides search services for our team.

## Indexing

The indexing step is done as part of [deploy](https://github.com/GoogleChrome/web.dev/wiki/Deploying-the-site).
The [script](https://github.com/GoogleChrome/web.dev/blob/main/algolia.js) uses the generated file (built [via 11ty here](https://github.com/GoogleChrome/web.dev/blob/main/src/site/content/pages.njk)) to:

- index all new pages
- remove any items indexed in the past (i.e., now missing)

## Search

The search side is implemented as a Web Component [here](https://github.com/GoogleChrome/web.dev/tree/main/src/lib/components/Search).