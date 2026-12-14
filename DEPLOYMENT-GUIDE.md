# InkCraft deployment guide

InkCraft is a static site. No backend or paid service is required.

## Cloudflare Pages (free static hosting)
1. Extract the production ZIP.
2. Create a Git repository and commit the contents of the `InkCraft-Production` folder (the folder containing `index.html`).
3. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository and branch.
5. Use no build command (leave it blank) and set the output directory to `/` if the repository root contains `index.html`.
6. Deploy. Open the generated HTTPS URL and test a first visit, reload, then offline access.

Direct upload/deployment options may vary in the Cloudflare dashboard; Git integration is the repeatable path.

## GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of the production folder so `index.html` is at the repository root (or in the selected publishing folder).
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select the publishing branch and `/ (root)` (or `/docs` if you placed the files there).
5. Save and wait for the Pages URL. HTTPS is required for service-worker/PWA features.

## Offline and local-file behavior
- First visit online over HTTPS allows the service worker to cache the app shell.
- After a successful cache install, reload once and test by disabling network.
- Browser install prompts vary by browser and device.
- Opening `index.html` directly from disk works for core features, but service workers and PWA installation are unavailable from `file://`.
