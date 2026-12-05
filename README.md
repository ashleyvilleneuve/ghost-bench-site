# Ghost Bench Studio

One-page site for ghostbench.studio. Everything served lives in `public/` (plain static files, no build step):

- `index.html` the page
- `404.html` not-found page
- `_headers` basic security headers
- `og.png`, `apple-touch-icon.png` link-preview image and home-screen icon
- `robots.txt`, `sitemap.xml`

Deployed on Cloudflare Workers static assets from `main`. `wrangler.jsonc` points Wrangler at `public/`, so the dashboard's deploy command, `npx wrangler deploy`, works with no build command.
