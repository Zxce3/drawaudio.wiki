# Deployment

## Hosting

- **GitHub Pages** serves the static `build/` folder, deployed by GitHub Actions on every push to `main`.
- **Custom domain** `drawaudio.zxce3.net`, with DNS and proxy on **Cloudflare** (managed `robots.txt` block, caching, HTTPS).

## Build

`@sveltejs/adapter-static` with `prerender.entries: ['*', '/sitemap.xml']` and `trailingSlash = 'always'`, so every route becomes `folder/index.html`, which Pages serves at `/folder/`. No SPA fallback is needed because every page is prerendered.

## Pipeline

See `.github/workflows/deploy.yml`. Permissions are `contents: read`, `pages: write`, `id-token: write`; the concurrency group `pages` cancels superseded runs. Steps: build, SEO audit, configure Pages, upload artifact, deploy.

## Releasing

1. `bun test && bun run check` locally.
2. Merge or push to `main`.
3. Wait for the **Deploy to GitHub Pages** run (Actions tab).
4. Verify the live site: home, `/examples/`, one `/examples/<id>/`, `/sitemap.xml`.
5. Users with the app open see an "update available, Reload" banner ([[PWA and Offline]]).

## Repository variables

| Variable | Use |
| --- | --- |
| `GOOGLE_SITE_VERIFICATION` | Token for the Google Search Console meta tag (optional) |
| `BING_SITE_VERIFICATION` | Token for Bing Webmaster Tools (optional) |

Set under Settings → Secrets and variables → Actions → Variables, then re-run the workflow.

## Cloudflare notes

After a deploy, Cloudflare may serve cached HTML for a short time; use Caching → Purge Cache if needed. The service worker cache is versioned per build, so users are not stuck on old assets.

## The wiki

This wiki is a separate git repository, `https://github.com/Zxce3/drawaudio.wiki.git`. Clone it, edit the Markdown files and push to `master`/`main`; changes appear immediately. Images are in `images/` and are referenced with relative paths.
