The chrome-devrel-review-bot ([repo](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot)) is a GitHub App originally created by Kayce. It runs a handful of audits found in the [markdown.js](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot/blob/main/audits/markdown.js) file. The bot is hosted on Glitch. The Glitch app is owned by Ewa.

Under the hood it's using [Markdownlint](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot/blob/ab1f0be5e300515967d6871423335f44e13f25b6/audits/markdown.js#L71-L72) to lint new pages.

## Updating the bot

If you make changes to the bot's source on GitHub, you can import these changes into Glitch. There are instructions in the [README](https://github.com/GoogleChromeLabs/chrome-devrel-review-bot#deploying).