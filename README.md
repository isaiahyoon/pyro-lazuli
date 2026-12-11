# Pyro Lazuli

The official artist website for Pyro Lazuli, with links to Spotify, Apple Music, YouTube, and contact information for Isaiah Yoon.

## Run locally

This is a static site with no build step or dependencies. Serve the repository root with any static file server, for example:

```sh
python3 -m http.server 8000
```

Visit `http://localhost:8000`.

## Publishing

Publish the repository root to a static hosting provider and connect `pyrolazuli.com` through that provider's domain and DNS settings. The canonical URL and social preview metadata already point to `https://pyrolazuli.com/`; they will work publicly once the site and domain are live.

For Cloudflare Pages, the repository root is the build output directory (`.`); no build is needed. A Git-connected deployment requires the site files to be committed and pushed first. See Cloudflare's [static HTML](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) and [custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/) documentation for setup.

The homepage is `index.html`; the catalog, artist, and contact pages are in `catalog/index.html`, `artist/index.html`, and `contact/index.html`. Their directory URLs work with a static server. `_redirects` preserves the old catalog URL on Cloudflare Pages. The social preview is `assets/social-preview.png`; its editable SVG source is `assets/social-preview.svg`, layered over `assets/social-preview-art.jpg`.
Keep the homepage's Art & Sound collection in catalog order, with each card linking to its corresponding catalog anchor.
The Atlanta image and cover artwork in `assets/` are web-sized copies of Isaiah Yoon's supplied images.
When changing `styles.css`, update its version query in all HTML pages so returning visitors receive the new styles instead of a cached copy.

## Rights

Copyright (c) 2026 Isaiah Yoon. All rights reserved. See [LICENSE](LICENSE).
