# VAULT Support Page

Single-file static support page for the VAULT App Store submission. Apple
requires a public HTTPS Support URL — this file is what gets hosted there.

## Quick deploy to GitHub Pages (5 minutes)

1. Create a new public repo on GitHub. Suggested name: `vault-support`.
2. Add `index.html` to the root of that repo and push.
   ```bash
   cd /Users/tahir/Appdevelopment/Vault/iOS/SupportPage
   git init
   git add index.html README.md
   git commit -m "Initial support page"
   git branch -M main
   git remote add origin https://github.com/<your-username>/vault-support.git
   git push -u origin main
   ```
3. On github.com, go to **Settings → Pages**.
   - **Source:** Deploy from a branch.
   - **Branch:** `main`, folder `/ (root)`.
   - Save.
4. After ~30 seconds GitHub will show your live URL, usually:
   `https://<your-username>.github.io/vault-support/`
5. Open it in a browser to confirm it loads.
6. Paste that URL into App Store Connect → Vault → iOS Version 1.0 → **Support URL** field.

## Alternative hosts

If you don't want to use GitHub Pages:
- **Netlify Drop** — drag the folder onto https://app.netlify.com/drop. Free, instant HTTPS.
- **Cloudflare Pages** — same idea, free tier.
- **Carrd** — paid for custom domains; not necessary if you're happy with `*.github.io`.

## Updating later

Just edit `index.html` and push again. Apple doesn't care about the content
beyond it being reachable and relevant to your app, so you can keep iterating
without re-submitting to App Review.
