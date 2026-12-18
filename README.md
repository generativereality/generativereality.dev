# generativereality.dev

The home page for the generativereality open-source tools: https://generativereality.dev

Plain static files in `public/`, served by Cloudflare Pages (project `generativereality-dev`). No build step.
Every push to `main` deploys: `.github/workflows/deploy.yml` uploads `public/` with wrangler, using the
repo secret `CLOUDFLARE_API_TOKEN` (Pages edit on the Augmented Mind account).
