The chrome-devrel-review-bot ([repo](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot)) is a GitHub App created by Kayce. It runs a handful of audits found in the [markdown.js](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot/blob/main/audits/markdown.js) file. The bot is hosted on Glitch. The Glitch app is owned by Sam.

Under the hood it's using [Markdownlint](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot/blob/ab1f0be5e300515967d6871423335f44e13f25b6/audits/markdown.js#L71-L72) to lint new pages.

We may want to look into consolidating this bot with our GitHub Actions since we also do markdown linting there.