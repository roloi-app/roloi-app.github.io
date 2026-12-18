# Roloi website

The public pages for Roloi, served by GitHub Pages: `index.html`, `privacy.html` (privacy policy) and
`support.html`, with one stylesheet. Plain static HTML: no scripts, no cookies, no analytics, no outside
fonts. `.nojekyll` tells GitHub Pages to serve the files as they are.

Pages: Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.

The pages are written in the app's main repository and copied here, filled, by its
`tools/site-fill.ps1 -Email <contact> -Repo <this folder>`. Edit them there, not here.
