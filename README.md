# strixtechnical.com

Website for Strix Technical Services LLC, served by Cloudflare Workers (free plan).

- Pages: `index.html` (home, three doors), `lenders.html`, `oil-gas.html`, `agriculture.html`. Each page carries its own copy of the styles, logo sprite, header, footer, and form script, so a style change goes into all four. Photos and icons sit next to them at the top level.
- Every push to `main` deploys automatically through Cloudflare's GitHub connection (Worker `strix-site`).
- `wrangler.jsonc` tells Cloudflare to serve this folder as static files. `.assetsignore` keeps the repo files (this README, the config) from being served.
- DNS for strixtechnical.com lives in Cloudflare. The domain is still registered at Squarespace.
- The request form posts to a Google Apps Script web app in the Strix Google Drive
  ("Strix Leads" sheet). Its URL is the `FORM_ENDPOINT` value near the bottom of each page.
- Cloudflare's free terms don't allow collecting card numbers on this site. Payments would need a hosted checkout elsewhere.
