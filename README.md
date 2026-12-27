# Unsearch — Visual Discovery

A responsive image-search experience powered by the Unsplash Search Photos API.

## Features

- Search photography by keyword.
- Quick search suggestions for common themes.
- Responsive masonry-style image gallery.
- Creator attribution and links to original Unsplash pages.
- Pagination, loading feedback and readable error states.
- Lazy-loaded image results.

## Run locally

Serve the repository root with a local static HTTP server and open the local address in a browser.

## GitHub Pages

The included GitHub Actions workflow deploys the static site from the repository root on pushes to `main`. Search results still require a valid Unsplash API access key and network access.

## API key and security

The Unsplash access key is visible in the static client. Treat it as a public client credential, never as a secret. Restrict it to the expected application/domain in Unsplash developer settings, monitor usage and rotate it if abused. For a production product requiring stronger key protection or rate-limit control, put API requests behind a backend or edge function.

## Files

- `index.html` — page structure, search interface and API integration.

## License

No license is declared.
