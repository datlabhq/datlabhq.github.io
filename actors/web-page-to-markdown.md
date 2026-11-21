# Web Page to Markdown for LLM & RAG: Fast URL Fetcher

Turn any list of URLs into clean Markdown, text and metadata for LLMs, RAG and AI agents. Plain HTTP first, a headless browser only when a page needs JavaScript. Respects robots.txt. First 100 pages each month are free.

Store page: https://apify.com/datlab/web-page-to-markdown
Full docs (Markdown): https://apify.com/datlab/web-page-to-markdown.md

## Quick reference

**Use it when:** You have a list of known URLs and need each page as clean Markdown (main content only) plus metadata, one result per URL.

**Don't use it when:** You need to discover pages by crawling a site (use datlab/site-to-markdown-crawler) or you only have search terms (this actor does no web search).

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~web-page-to-markdown/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://docs.apify.com/academy/web-scraping-for-beginners"}], "outputFormats": ["markdown"]}'
```

**Output fields:** `url`, `markdown`, `metadata.title`, `metadata.description`, `metadata.canonicalUrl`, `links`, `wordCount`, `tokenEstimate`, `crawl.renderedWith` (whether HTTP or a browser was used), `error` (set when the page failed, not billed).

**Cost:** First 100 pages each month are free. Then $0.0005 per page fetched over HTTP, $0.001 per page that needed a browser, plus $0.00005 per run start. Failed and robots-blocked pages are not billed. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/web-page-to-markdown` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
