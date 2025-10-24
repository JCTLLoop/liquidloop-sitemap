# LiquidLooop — GitHub Pages Sitemap

This folder contains a valid `sitemap.xml` that you can host on **GitHub Pages** so that Google receives the correct `Content-Type: application/xml` header.

## Quick Setup (no terminal required)
1. Create a new GitHub repository (e.g., `liquidloop-sitemap`), Public.
2. Upload **sitemap.xml** (from this package) to the repository root.
3. Go to **Settings → Pages**.
4. Under "Build and deployment", set **Source = Deploy from a branch**.
5. Select **Branch = main** and **/ (root)**, then **Save**.
6. Wait ~1–2 minutes. Your sitemap URL will be:
   ```
   https://<your-username>.github.io/liquidloop-sitemap/sitemap.xml
   ```

## Verify the correct Content-Type
Run (or use an online header checker):
```
curl -I https://<your-username>.github.io/liquidloop-sitemap/sitemap.xml
```
Expect:
```
HTTP/1.1 200 OK
Content-Type: application/xml; charset=utf-8
```

## Submit to Google Search Console
1. Open **Google Search Console** → your property for `https://www.liquidloop.eu/`.
2. Go to **Sitemaps** (left sidebar).
3. Paste the FULL GitHub Pages URL to your sitemap, e.g.:
   ```
   https://<your-username>.github.io/liquidloop-sitemap/sitemap.xml
   ```
4. Click **Submit**.

### (Optional) Also hint Google from your domain
In Webflow → **Project Settings → SEO → robots.txt**, add:
```
Sitemap: https://<your-username>.github.io/liquidloop-sitemap/sitemap.xml
```

## Keeping it up to date
Edit `sitemap.xml` whenever you add/remove pages. Update `<lastmod>` dates (ISO format: 2025-10-24).

## Notes
- Do **not** place HTML comments or extra markup other than what is already in `sitemap.xml`.
- Keep the file at repository **root** so the URL is simply `/sitemap.xml`.
