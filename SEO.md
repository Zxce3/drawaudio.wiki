# SEO

The site is static and prerendered, so crawlers get full HTML.

## Pieces

| Piece | Where |
| --- | --- |
| Constants, titles, descriptions, JSON-LD builders | `src/lib/seo.ts` |
| Head tags component | `src/lib/components/Seo.svelte` |
| Example page data | `src/lib/examples.ts` |
| Routes | `/`, `/examples/`, `/examples/[id]/` |
| Sitemap | `src/routes/sitemap.xml/+server.ts` (prerendered, build date as `lastmod`) |
| robots | `static/robots.txt` (allows all, points at the sitemap; Cloudflare adds its managed block live) |
| Social image | `static/og-image.png`, 1200×630 |
| Audit | `scripts/audit-seo.ts` |

## What every page gets

- a unique `<title>` and meta description of sensible length;
- a canonical URL on `https://drawaudio.zxce3.net` (trailing slash, set by `trailingSlash = 'always'`);
- Open Graph and Twitter tags with an absolute image URL and alt text;
- exactly one `<h1>`;
- JSON-LD: `WebApplication` and `WebSite` on the home page, `BreadcrumbList` on the examples pages;
- an entry in the sitemap (23 URLs: home, the gallery and 21 songs).

`jsonLdScript` escapes `<` so data cannot close the script tag.

## Audit

```bash
bun run build
bun run audit:seo
```

It walks `build/**/index.html` and checks titles, descriptions, canonicals, OG tags, h1 count, JSON-LD validity and sitemap membership. It also runs in CI before the deploy ([[Testing and CI]]).

## Search Console and Bing

Optional verification meta tags are added to the home page when the build has `PUBLIC_GOOGLE_SITE_VERIFICATION` or `PUBLIC_BING_SITE_VERIFICATION` (set from repository variables `GOOGLE_SITE_VERIFICATION` and `BING_SITE_VERIFICATION`). The one-time steps, which need your Google account, are in `docs/search-console.md` in the main repository.

## Quality targets

Lighthouse: accessibility 100, SEO 100, best practices 100, performance about 86 to 93. Slider thumbs are 24 px for touch targets.
