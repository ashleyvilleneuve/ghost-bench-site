# Ghost Bench Studio

One-page site for ghostbench.studio. The page is `public/index.html`, with no build step.

Deployed on Cloudflare Workers (static assets) from this repo. `wrangler.jsonc` points Wrangler at `public/`, so the dashboard's default deploy command, `npx wrangler deploy`, works with no build command.
