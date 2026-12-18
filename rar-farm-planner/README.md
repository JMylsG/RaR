# Run a Restaurant! Farm Planner

Unofficial fan-made farm planner for the Roblox game *Run a Restaurant!*. Not affiliated with the game's developers.

© 2026 Myls (@Mylxis). All rights reserved.

## Structure

- `public/index.html`: the whole planner (one self-contained file)
- `public/_headers`: basic security headers
- `wrangler.jsonc`: Cloudflare config (static files only)

## Run locally

    npm install
    npm run dev

## Deploy

Pushing to `main` deploys automatically once the repo is connected in Cloudflare (Workers & Pages → Create → Import a repository). Manual deploy: `npm run deploy`.
