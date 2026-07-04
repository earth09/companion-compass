# Companion Compass — placeholder site

A minimal placeholder/landing page while the full site is being built.
Static HTML + CSS, no build step — deploys straight to GitHub Pages.

## Deploy to GitHub Pages

1. **Create a new repo on GitHub** (e.g. `companion-compass`).
   - Can be a project repo (`username/companion-compass`) or your user
     site (`username/username.github.io` — this one serves at the root
     domain `username.github.io` with no extra config).

2. **Push these files to the repo root:**
   ```bash
   cd companion-compass
   git init
   git add .
   git commit -m "Initial placeholder site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/companion-compass.git
   git push -u origin main
   ```

3. **Enable Pages:**
   - Go to the repo → **Settings** → **Pages**
   - Under "Build and deployment", set **Source** to `Deploy from a branch`
   - Branch: `main`, folder: `/ (root)`
   - Save

4. **Wait ~1 minute**, then your site is live at:
   - `https://<your-username>.github.io/companion-compass/` (project repo), or
   - `https://<your-username>.github.io/` (if you named the repo `<username>.github.io`)

## Custom domain (optional, later)

If you buy a domain, add a `CNAME` file at the repo root containing just
the domain (e.g. `companioncompass.com`), then point your domain's DNS
`A` records at GitHub's IPs (documented in GitHub's Pages docs) or a
`CNAME` record at `<your-username>.github.io`.

## Before you submit this URL to CrakRevenue

- Update the `mailto:` address in `index.html` to your real email.
- Swap "Companion Compass" for your actual site name if you land on one.
- This page is intentionally non-explicit/informational — keep it that
  way as long as it's hosted on GitHub Pages, since their terms restrict
  sexually explicit content. Explicit content should live on your
  self-hosted site once that's ready.
