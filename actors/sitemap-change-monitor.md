# Sitemap Extractor & Change Monitor (new/removed/updated URLs)

Extract every URL from any website's sitemaps (robots.txt, sitemap index, nested, .gz, news/image/video, RSS/Atom) with lastmod, changefreq and priority. Schedule it for added, removed and updated URLs, plus optional page-content checks. First 500 URL results and 10 page checks each month are free.

Store page: https://apify.com/datlab/sitemap-change-monitor
Full docs (Markdown): https://apify.com/datlab/sitemap-change-monitor.md

## Quick reference

**Use it when:** You need every URL in a site's sitemaps, or want to know which URLs were added, removed or had their lastmod changed since the last run, optionally with a content check of specific pages.

**Don't use it when:** You need the full page text (use datlab/web-page-to-markdown) or the site has no sitemap or RSS feed.

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~sitemap-change-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": ["https://crawlee.dev"], "trackChanges": true, "onlyChanges": true}'
```

**Output fields:** `url`, `lastmod`, `changeType` (`added`, `removed`, `lastmodChanged` when monitoring), `previousLastmod`, `site`, `sitemapUrl`, `recordType`. Page checks add `changed`, `changedFields`, `statusCode`, `title`, `contentHash`.

**Cost:** First 500 URL results and 10 page checks each month are free. Then $0.0003 per URL result, $0.002 per page check, plus $0.00005 per run start. Use `maxUrls` and `onlyChanges` to cap spend. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/sitemap-change-monitor` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
