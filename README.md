# VT Alpine Ski Team Website

The website for the Virginia Tech Alpine Ski Team, hosted free on GitHub Pages.

## Put it online (first time)

1. Sign in to GitHub (ideally a club account that officers can pass down).
2. Click **New repository**. Name it something like `vt-alpine-ski`, set it to **Public**, and create it.
3. On the empty repo page, click **uploading an existing file**.
4. Drag in **everything inside this folder** (all the `.html` files, `main_style.css`, the `assets` folder, and this README). Click **Commit changes**.
   - If GitHub won't take the whole `assets` folder at once, upload it in a few batches. Keep the same folder names.
5. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, and click **Save**.
6. Wait a minute or two, then refresh that page. It will show your link, like:
   `https://YOUR-USERNAME.github.io/vt-alpine-ski/`

Share that link with anyone.

## Updating the site

See `HOW-TO-UPDATE.md`.

## Adding a custom domain later

Buy a domain (Cloudflare or Porkbun), then in **Settings > Pages > Custom domain** enter it and click Save. Add the DNS records GitHub shows you at your domain registrar, then turn on **Enforce HTTPS** once it's available.
