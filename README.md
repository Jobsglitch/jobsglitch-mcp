<p align="center"><img src="logo.png" width="96" alt="JobsGlitch"></p>

# JobsGlitch MCP server

Search over a million live jobs taken straight from employers' own hiring systems.

JobsGlitch indexes jobs from Greenhouse, Lever, Workday, Ashby, SmartRecruiters, iCIMS, Amazon, Google and others, across 85+ countries and every sector, from interns to C-suite. Jobs are not copied from other job boards, and every listing links to the employer's own posting.

Connect it to your assistant and ask in plain language: search by role, skills, location, pay, seniority, employment type and remote; open a job for its summary, skills and pay; find similar roles; see what a role pays and where it is hiring.

**Endpoint:** `https://jobsglitch.com/mcp` (Streamable HTTP). Older clients: `https://jobsglitch.com/mcp/sse` (SSE).

**Access.** Without a key the server is a small preview: 5 jobs a call, short summaries, links to JobsGlitch job pages, 50 calls a day per address. For more, sign in at [jobsglitch.com/developer](https://jobsglitch.com/developer?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing), create a key and send it as `Authorization: Bearer <key>`.

| Plan | Use | Calls | Jobs a call | Links | Descriptions |
|---|---|---|---|---|---|
| Free | Personal, non-commercial | 100 a day | 20 | JobsGlitch job page | Summary |
| Starter, $49 a month | One commercial product, with a link back | 10,000 a month | 50 | JobsGlitch job page | Summary |
| Growth, $199 a month | Commercial, with a link back | 100,000 a month | 100 | Employer's apply link | Full |
| Data license, from $999 a month | Bulk access and redistribution | By contract | 100 | Employer's apply link | Full |

Limits apply per account, to the MCP server and the REST API together. Use is governed by the [API terms](https://jobsglitch.com/developer/terms). All tools only read.

## Connect

**Claude (claude.ai and Claude Desktop):** Settings → Connectors → Add custom connector → URL `https://jobsglitch.com/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http jobsglitch https://jobsglitch.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "jobsglitch": { "url": "https://jobsglitch.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "jobsglitch": { "type": "http", "url": "https://jobsglitch.com/mcp" }
  }
}
```

With a key, add the header, for example in Cursor:

```json
{
  "mcpServers": {
    "jobsglitch": {
      "url": "https://jobsglitch.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `search_jobs` | Search live jobs by keywords, skills, location, salary range, seniority, employment type, remote and posting age |
| `get_job_details` | One job: summary, skills, pay and whether it is still open. The full description and the employer's apply link come with Growth and Data license keys |
| `find_similar_jobs` | Jobs most like a given job, optionally in chosen locations |
| `get_market_stats` | Salary bands, top hiring locations and top categories, for the whole index or one role or skill |
| `get_platform_stats` | Size of the index, remote and with-pay job counts, and the hiring systems covered |

## Try asking

1. Find senior product manager jobs in Berlin posted in the last 14 days that state the pay.
2. What do data engineer roles in London pay right now? Show me the salary bands.
3. Show remote Rust jobs, newest first, with the pay where it is stated.
4. I like this job (paste a JobsGlitch link). Find ten similar roles in Toronto.
5. Is Stripe hiring for sales roles in Dublin? List the roles and what they pay.

## REST API

The same data is available as a REST API: [OpenAPI spec](https://jobsglitch.com/api/public/v1/openapi.json) · [docs](https://jobsglitch.com/api/public/v1/docs).

## Links

[Website](https://jobsglitch.com/?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing) · [Developer page](https://jobsglitch.com/developer?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing) · [Privacy](https://jobsglitch.com/privacy) · [Terms](https://jobsglitch.com/terms) · [API terms](https://jobsglitch.com/developer/terms) · Support: admin@jobsglitch.com

This repository holds the listing files (`server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io)); the server itself is hosted at jobsglitch.com.
