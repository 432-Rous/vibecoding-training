# vibecoding-training
"Vibe Coding with Software Engineering Principles" repository

## Deployment

The GitHub Actions workflow deploys the static files in `public/` to Cloudflare
Workers on pushes to `main` or when manually triggered. Add the site files to
that directory before deploying; no build step is configured.

In the repository's Actions settings, set the `CLOUDFLARE_WORKER_NAME` variable
and the `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` secrets. The API
token must have permission to deploy Workers in the specified account.
