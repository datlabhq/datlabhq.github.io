# SAM.gov Contract Opportunities (US Federal, No API Key)

US federal contract opportunities from SAM.gov's official public daily extract. Filter by keyword, NAICS, PSC, set-aside, notice type, agency, state and posted date. No API key, no login, no contact-person data. First 100 notices each month are free.

Store page: https://apify.com/datlab/sam-gov-contract-opportunities
Full docs (Markdown): https://apify.com/datlab/sam-gov-contract-opportunities.md

## Quick reference

**Use it when:** You need US federal contract opportunities or awards from SAM.gov filtered by keyword, NAICS, PSC, set-aside, agency, state or posting date. No SAM.gov API key needed.

**Don't use it when:** You need contact names, emails or phones (excluded on purpose) or non-US tenders.

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~sam-gov-contract-opportunities/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["software"], "naicsCodes": ["5415"], "postedWithinDays": 7, "maxItems": 100}'
```

**Output fields:** `noticeId`, `solicitationNumber`, `title`, `noticeType`, `department`, `subTier`, `naicsCode`, `pscCode`, `setAside`, `postedDate`, `responseDeadline`, `popState`, `awardAmount`, `awardee`, `url`, optional `description`.

**Cost:** First 100 notices each month are free. Then $0.0015 per notice returned ($1.50 per 1,000) plus $0.00005 per run start. Use `maxItems` to cap spend. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/sam-gov-contract-opportunities` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
