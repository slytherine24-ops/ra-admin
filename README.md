# RA Admin Panel — home screen launcher

Static landing page for GitHub Pages. It redirects to the Admin Panel (Apps Script `/exec?page=admin`) and provides a manifest and icon so the page can be added to a phone's home screen.

## Files
- `index.html` — redirect to the Admin Panel, plus manifest/icon links
- `manifest.json` — app name, colors, start URL
- `icon.svg` — home-screen icon

## Enable GitHub Pages
Repo Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)`.

Site URL: `https://<github-username>.github.io/<repo-name>/`

## Install on phone
- Android Chrome: open the site → ⋮ → **Install app** / **Add to home screen**
- iPhone Safari: open the site → Share → **Add to Home Screen**

## Notes
- The Admin Panel URL is hardcoded in `index.html` (two places). Change both if the Apps Script deployment changes.
- The repo is public. The Apps Script URL is visible in the page source. Admin data still requires Google sign-in.
- Standalone mode may exit to the browser after the redirect to `script.google.com`. Test on a phone.
- iPhone home-screen icon uses `icon.svg`; iOS may show a generic or snapshot icon instead of this one.
