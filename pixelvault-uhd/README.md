# PixelVault UHD

A responsive, dark-theme static wallpaper discovery website starter for `wallpapers.saraslabs.in`.

## Files
- `index.html` — homepage and wallpaper gallery
- `styles.css` — responsive design system
- `script.js` — category filters, search, preview dialog and gallery rendering
- `about.html`, `privacy.html`, `terms.html`, `contact.html` — starter policy and information pages
- `robots.txt`, `sitemap.xml`, `favicon.svg` — SEO and site metadata

## Run locally
Open `index.html` in a browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages with the custom subdomain
1. Create a GitHub repository, for example `pixelvault-uhd`.
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. In the Pages custom-domain field, enter `wallpapers.saraslabs.in` and save. GitHub will create a `CNAME` file.
5. In the DNS manager for `saraslabs.in`, add a CNAME record:
   - Host/Name: `wallpapers`
   - Target/Value: `<your-github-username>.github.io`
   - TTL: default
6. Wait for DNS propagation, then enable **Enforce HTTPS** in GitHub Pages.
7. Verify `https://wallpapers.saraslabs.in/`, `/robots.txt` and `/sitemap.xml`.

## Before public launch
- Replace the sample Unsplash image references with a curated set of original or properly licensed wallpaper files. Do not assume an image is free for redistribution just because it is visible online.
- Update the contact email and legal/operator details in the policy pages.
- The ad slot is intentionally only a placeholder. Apply for AdSense after the site has substantial original content and required disclosures. Once approved, add the exact AdSense code and publisher ID supplied by Google; never click your own ads or encourage invalid traffic.
- Add Google Search Console, verify the domain, submit the sitemap, and monitor indexing and Core Web Vitals.
- This static starter does not yet have individual wallpaper detail URLs, user accounts, uploads, or a server-side image library.

## AdSense integration
After approval, add Google's exact site-wide AdSense script to the `<head>` and place approved ad-unit snippets in the reserved ad slot. Keep ads clearly distinguishable from wallpaper controls and do not place them where accidental clicks are likely.
