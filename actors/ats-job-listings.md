# ATS Job Listings: Personio, Teamtailor, Workable, Recruitee

Get open jobs from company career sites on Personio, Teamtailor, Workable and Recruitee in one unified, PII-free format. Paste careers URLs or company slugs and filter by keyword, location, department or remote. First 100 jobs each month are free.

Store page: https://apify.com/datlab/ats-job-listings
Full docs (Markdown): https://apify.com/datlab/ats-job-listings.md

## Quick reference

**Use it when:** You need open jobs from companies whose careers pages run on Personio, Teamtailor, Workable or Recruitee, in one schema, with keyword, location, remote and recency filters.

**Don't use it when:** You need LinkedIn or Indeed jobs, other ATS platforms (Greenhouse, Lever, SmartRecruiters) or recruiter contact details (they are stripped).

**Call it** (synchronous, returns the dataset items as JSON):

```bash
curl -X POST "https://api.apify.com/v2/acts/datlab~ats-job-listings/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"careersUrls": ["https://apply.workable.com/ottimate/"], "teamtailorCompanies": ["agilelab"], "maxItems": 100}'
```

**Output fields:** `title`, `company`, `platform`, `location`, `country`, `remote`, `workplaceType`, `department`, `employmentType`, `postedAt`, `url`, optional `description`.

**Cost:** First 100 jobs each month are free. Then $0.0015 per job returned ($1.50 per 1,000) plus $0.00005 per run start. Use `maxItems` to cap spend. Platform usage is included.

**MCP:** add `https://mcp.apify.com/?tools=datlab/ats-job-listings` to your MCP client (Claude, Cursor, VS Code) to get this actor as a tool.
