# Website to Markdown Crawler for LLM & RAG (Sitemaps, JS)

Crawl a whole website into clean Markdown and text for LLMs, RAG and vector databases. Fast HTTP crawling with an automatic headless-browser fallback for JavaScript pages. Sitemaps, llms.txt, globs, depth limits. Respects robots.txt. First 300 pages each month are free.

Store page: https://apify.com/datlab/site-to-markdown-crawler
Full docs (Markdown): https://apify.com/datlab/site-to-markdown-crawler.md

## Quick reference

**Use it when:** You need a whole docs site or section turned into Markdown for RAG or an agent knowledge base. It follows links under the start URL.

**Don't use it when:** You already know the exact URLs (use datlab/web-page-to-markdown) or the site needs a login.

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~site-to-markdown-crawler/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://docs.apify.com/academy/web-scraping-for-beginners"}], "maxCrawlPages": 50}'
```

**Output fields:** `url`, `markdown`, `text`, `metadata` (title, description, canonical, language), `crawl.depth`, `crawl.renderedWith`, `wordCount`, `tokenEstimate`. Optional `links`, `htmlUrl`, `screenshotUrl`, `fileUrl`.

**Cost:** First 300 pages each month are free. Then $0.0001 per HTTP page, $0.00035 per browser-rendered page, $0.0005 per saved file, plus $0.00005 per run start. Set `maxCrawlPages` to cap spend. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/site-to-markdown-crawler` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
