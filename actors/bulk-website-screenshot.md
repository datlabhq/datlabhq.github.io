# Bulk Website Screenshot: Full Page, Mobile, PNG/JPEG/PDF

Capture screenshots of many websites in one run: full page or viewport, PNG, JPEG or PDF, desktop or mobile devices, dark mode, single-element capture, hidden selectors and cookie banners. Public image URLs in the dataset. First 25 screenshots each month are free (start fee still charged).

Store page: https://apify.com/datlab/bulk-website-screenshot
Full docs (Markdown): https://apify.com/datlab/bulk-website-screenshot.md

## Quick reference

**Use it when:** You need PNG or JPEG screenshots (full page or viewport, desktop or mobile) of a list of URLs and want a public image URL back for each.

**Don't use it when:** You need the page text (use datlab/web-page-to-markdown) or pages behind a login.

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~bulk-website-screenshot/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": [{"url": "https://apify.com"}], "fullPage": true, "format": "png"}'
```

**Output fields:** `url`, `screenshotUrl` (direct image link in the run key-value store), `width`, `height`, `sizeBytes`, `title`, `httpStatusCode`, `error`.

**Cost:** First 25 screenshots each month are free (the start fee is still charged). Then $0.0006 per screenshot plus $0.003 per run start, so batch many URLs in one run. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/bulk-website-screenshot` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
