Imgix is our image CDN.

## Sources
Unlike some image CDNs, with Imgix you do not upload your images to their servers. Instead, you host your images (either in a GCS bucket, or on your own server) and Imgix will act as a reverse proxy to these images. Imgix calls the place where you host your images a **Source**. The source for both web.dev and developer.chrome.com is a GCS bucket called `web-dev-uploads` which is part of the `chrome-gcs-uploader` GCP project. It is configured in imgix in [the Sources tab](https://dashboard.imgix.com/sources).

_TODO_: Michael & Sam - There are multiple sources listed in the tab. Both webdev and web-dev are receiving traffic. Which one(s) should we keep?

## GCS Uploader
The GCS uploader is a portal to allow Googlers to upload images and videos to be hosted for web.dev or developers.chrome.com.

- [GitHub project](https://github.com/GoogleChromeLabs/chrome-gcs-uploader)
- [Live site](https://web-dev-uploads.web.app/)

### Adding external users
To add a non-Googler to the GCS uploader, add their email address to the list of [allowed users](https://github.com/GoogleChromeLabs/chrome-gcs-uploader/blob/main/functions/allowedusers).