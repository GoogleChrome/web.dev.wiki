[Pullapprove](https://www.pullapprove.com/) is a GitHub app that we pay for that let's us define owners for content areas. These owners can approve PRs which will then unlock the merge button.

## Users and teams
You can configure pullapprove to either use individuals or github teams for approvers. The magic of pullapprove is that you can also use a tilde (`~`) to silently mark a person or group as an approver. If someone is added to a pullapprove group in this way, then they can approve a PR, but they won't be automatically assigned as a reviewer in GitHub (which cuts down on email spam).

## Conditions
Pullapprove has a number of conditions that you can use to define when a PR should match a particular group of reviewers.

- [Example file glob condition](https://github.com/GoogleChrome/web.dev/blob/a4beb2fed3e9c966a96a6da761dc556235cff6fc/.pullapprove.yml#L36-L40)
- [Example PR title and label conditions](https://github.com/GoogleChrome/web.dev/blob/a4beb2fed3e9c966a96a6da761dc556235cff6fc/.pullapprove.yml#L51-L52)

## Example group
The [Learn CSS group](https://github.com/GoogleChrome/web.dev/blob/a4beb2fed3e9c966a96a6da761dc556235cff6fc/.pullapprove.yml#L22-L40) will be tagged in if a PR modifies a file in any of [these locations](https://github.com/GoogleChrome/web.dev/blob/a4beb2fed3e9c966a96a6da761dc556235cff6fc/.pullapprove.yml#L38-L40). It says that Una and Adam should always be assigned as the code reviewers. It also says that the web-dev-content, web-dev-eng, and web-dev-approvers teams can silently approve the PR.

## Debugging
When a PR is created, you can click the Details link next to the pullapprove check to see who needs to approve the PR ([screenshot](https://user-images.githubusercontent.com/1066253/135535292-d36af788-b833-40cf-939d-1b63bd9f18ba.png)). Clicking on the `Debug` tab in this view can give you a lot of useful information about why a certain group was (or wasn't) tagged in to review a PR.

Pullapprove also has [a guide on debugging](https://docs.pullapprove.com/testing/). If you need to test the pullapprove config you can:

- Create a new PR that modifies a file.
- Leave a **PR Review comment** ([screenshot](https://user-images.githubusercontent.com/1066253/135534922-5f4b9947-26f6-428b-a6a1-a0e12453a267.png)). In the PR Review comment, paste the contents of [the .pullapprove.yml file](https://github.com/GoogleChrome/web.dev/blob/main/.pullapprove.yml) for the site into the code block. (note the file I just linked to was for web.dev. Make sure you're including the right file if you're trying to debug developer.chrome.com).
- Submit the comment and look at the pullapprove details to figure out which group of reviewers should be assigned.

