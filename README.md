# UnSearch

A lightweight Unsplash image-search interface built as a single-page HTML application with Alpine.js and Tailwind CSS.

## Run locally

1. Clone this repository.
2. Open `index.html` in a browser, preferably through a local static server.
3. Enter a search term and use the page controls to browse result pages.

The app loads Alpine.js and Tailwind CSS from public CDNs and calls the Unsplash Search Photos API directly from the browser.

## API key and security

The Unsplash access key in this static client is visible to every visitor. Treat it as a **public client credential**, not a secret. Restrict the key to the expected application/domain in the Unsplash developer settings, monitor its usage, and rotate it if it is abused. Never put a private access token or server secret in this file.

For a production application, move the API call behind a small backend/proxy so rate limits, validation, and provider credentials can be managed server-side.

## Current scope and limitations

- Search and pagination are client-side.
- No backend, automated tests, persistent search history, or dedicated loading/error UI is included in the original prototype.
- Unsplash API availability and its usage policies govern image results.

## Structure

- `index.html` — markup, Alpine.js component, API request, and result rendering.
