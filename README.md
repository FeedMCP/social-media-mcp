# FeedMCP — Remote Social Media MCP Server & Unified Data API

[![MCP Transport: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable_HTTP-0f172a)](https://feedmcp.com/mcp/)
[![Auth: OAuth 2.1 & API Key](https://img.shields.io/badge/Auth-OAuth_2.1_%7C_Bearer_Key-2563eb)](https://feedmcp.com/docs/authentication/)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-16a34a)](https://feedmcp.com/openapi.json)
[![Live Status](https://img.shields.io/badge/Status-Live_Health-059669)](https://feedmcp.com/status/)

**FeedMCP** (`https://api.feedmcp.com/mcp`) is a hosted **Streamable HTTP MCP server** and **normalized pay-per-call REST API** for live public data across **YouTube, X (Twitter), Instagram, TikTok (+ TikTok Shop), LinkedIn, Reddit**, **4 major Ad Libraries** (Meta, Google Ads Transparency, LinkedIn, TikTok Europe), Threads, Telegram, Pinterest, Facebook, and cross-border platforms (Xiaohongshu/RedNote, Douyin, WeChat).

- **No context window bloat**: Exposes **4 compact meta-tools** (`find`, `describe`, `call`, `account`) instead of dumping 100+ single-endpoint tool schemas into your LLM on every turn.
- **Zero local infrastructure**: No Docker containers, no Playwright headless browsers, no residential proxy pools, and **no personal social media logins or cookies**.
- **OAuth 2.1 one-click sign-in** for **Claude (Desktop & Web)** and **ChatGPT**—or a spend-capped `Bearer` API key for **Claude Code, Cursor, OpenAI Codex CLI, Windsurf**, and backend scripts.
- **Agent spend guardrails**: Pure pay-per-call from **$0.0003** ($0/month minimum), **$0.00 on failed/not-found calls**, per-request `max_price` (`X-Max-Price`) ceilings, per-key spend caps, and 24-hour `Idempotency-Key` replay. New accounts get **$0.10 free trial credit** (no credit card required).

> **Note**: FeedMCP (`feedmcp.com`, official MCP Registry ID `com.feedmcp/mcp`) provides live social media and ad-library data APIs and is unrelated to open-source RSS/Atom `feed-mcp` readers.

---

## Why 4 Compact Tools Beat Mounting 6 Separate MCP Servers

Connecting individual MCP servers for YouTube, X, Instagram, TikTok, LinkedIn, and Reddit loads dozens or hundreds of JSON tool definitions into the prompt before your agent reads a single post—burning tens of thousands of input tokens and increasing wrong-tool calls.

FeedMCP keeps all **193 normalized endpoints** in a server-side catalog behind 4 tools:

| Tool | Purpose | Cost |
| --- | --- | --- |
| `find` | Search all 193 endpoints in plain English (e.g. `"youtube comments replies transcript"` or `"linkedin company ads"`), returning endpoint IDs and unit prices | **Free ($0.00)** |
| `describe` | Inspect exact parameters, normalized response fields, price, and a ready-to-run sample call for any endpoint | **Free ($0.00)** |
| `call` | Execute an endpoint with optional `max_price` (USD ceiling) and `idempotency_key`; billed only when public data is returned | **$0.0003–$0.04** ($0.00 on errors) |
| `account` | Check remaining USD balance and how much the current API key or OAuth session has spent against its cap | **Free ($0.00)** |

Full protocol specification: **[MCP Tools Reference](https://feedmcp.com/docs/mcp/)** · **[OpenAPI 3.1 Spec](https://feedmcp.com/openapi.json)**

---

## Platform Coverage & Transparent Per-Call Pricing

Every platform returns a **unified JSON schema** (`post`, `comment`, `account`, `ad`, `product`, `trend`, `transcript`)—no per-platform parser glue required.

| Platform | Endpoints | Key Public Data Capabilities (No Platform Login or Cookies) | Typical Price |
| --- | ---: | --- | --- |
| **[YouTube](https://feedmcp.com/apis/youtube/)** | 8 | Keyword video search (upload window, country, language — no 10,000-unit daily quota wall), channel lookup/search, top/newest comments, **paginated nested comment replies**, **timestamped video transcripts** | `$0.002` (`$0.006` transcript) |
| **[X (Twitter)](https://feedmcp.com/apis/x/)** | 21 | Keyword search, **full conversation threads**, quote tweets, user mentions, **X List timelines**, **X Community posts**, **long-form X Articles**, ranked country trends, AI video transcripts | `$0.0003/item` – `$0.005/page` |
| **[Instagram](https://feedmcp.com/apis/instagram/)** | 9 | Public creator profiles & post feeds, **keyword Reels search**, **hashtag posts**, paginated comments & **nested replies**, **AI Reel transcripts** — no creator OAuth grant needed | `$0.002` – `$0.003` (`$0.006` transcript) |
| **[TikTok & TikTok Shop](https://feedmcp.com/apis/tiktok/)** | 15 | Commercial-ready regional keyword video search, creator discovery, trending searches, paginated comments & replies, AI transcripts, **TikTok Shop product search & verified buyer reviews**, **TikTok EU Ads Library** | `$0.002` – `$0.004` (`$0.006` transcript) |
| **[LinkedIn](https://feedmcp.com/apis/linkedin/)** | 8 | Public profiles, company details, company page posts, keyword-indexed public posts, **LinkedIn Ad Library search & ad creatives**, video transcripts — **no LinkedIn login** | `$0.004` (`$0.006` transcript) |
| **[Reddit](https://feedmcp.com/apis/reddit/)** | 6 | Sitewide keyword post search, subreddit `hot` / `new` / `top` / `rising` feeds, subreddit metadata, post details & comments, Reddit video transcripts | `$0.004` (`$0.006` transcript) |
| **[Ad Libraries (Meta, Google, LinkedIn, TikTok EU)](https://feedmcp.com/roles/ads/)** | 12 | Search active & historical competitor ads across **Meta Ad Library**, **Google Ads Transparency Center**, **LinkedIn Ad Library**, and **TikTok Ads Library**, plus Meta video ad transcripts | `$0.004` (`$0.006` transcript) |
| **Threads · Telegram · Pinterest · Facebook** | 15 | Threads keyword search & replies; public Telegram channel messages & views (no MTProto); Pinterest pins & boards; public Facebook pages, posts & comments | `$0.002` – `$0.004` |
| **Cross-Border (Xiaohongshu/RedNote, Douyin, WeChat, Weibo, Bilibili, Zhihu)** | 99 | Optional global-to-China consumer & creator research behind the same API key and normalized schema | `$0.002` – `$0.04` |

Machine-readable catalog & live prices (free, no key): `GET https://api.feedmcp.com/v1/catalog` · [`prices.json`](https://feedmcp.com/prices.json)

---

## Quick Setup (30 Seconds)

### Option A: Claude & ChatGPT (Zero-Key OAuth 2.1)

No API key to copy—FeedMCP implements RFC 9728 OAuth 2.1 Protected Resource Metadata and dynamic client registration:

- **Claude.ai / Claude Desktop**: **Settings → Connectors → Add custom connector** → enter `https://api.feedmcp.com/mcp` → sign in with email in your browser ($0.10 free credit, no card) and click **Allow**.
- **ChatGPT**: **Settings → Apps & Connectors → Create** (developer mode) → URL `https://api.feedmcp.com/mcp`, Authentication **OAuth** → sign in and click **Allow**.

Step-by-step walkthrough: **[Connect Claude & ChatGPT via OAuth 2.1 MCP](https://feedmcp.com/answers/chatgpt-claude-oauth-mcp-reddit-x-youtube/)**

### Option B: Claude Code, Cursor, Codex & Windsurf (Spend-Capped API Key)

Grab a free `$0.10` trial key (no card) and set a per-key spend cap at **[feedmcp.com/console/keys](https://feedmcp.com/console/keys/?utm_source=github_mcp)**.

**Claude Code:**
```bash
export FEEDMCP_API_KEY="fmk_live_YOUR_KEY"

claude mcp add --transport http feedmcp https://api.feedmcp.com/mcp \
  --header "Authorization: Bearer $FEEDMCP_API_KEY"
```

**Cursor (`~/.cursor/mcp.json`):**
```json
{
  "mcpServers": {
    "feedmcp": {
      "url": "https://api.feedmcp.com/mcp",
      "headers": {
        "Authorization": "Bearer fmk_live_YOUR_KEY"
      }
    }
  }
}
```

**OpenAI Codex CLI (`~/.codex/config.toml`):**
```toml
[mcp_servers.feedmcp]
url = "https://api.feedmcp.com/mcp"
http_headers = { Authorization = "Bearer fmk_live_YOUR_KEY" }
```

All 12 client guides (including Windsurf, n8n, Dify): **[feedmcp.com/integrations](https://feedmcp.com/integrations/)**

---

## Matching REST API, OpenAPI & Zero-Dependency SDKs

Use the exact same endpoints and API key in backend cron jobs or Python/TypeScript pipelines:

```bash
pip install feedmcp-sdk
# or TypeScript / Node.js:
npm install feedmcp
```

```python
import os, uuid, requests

API = "https://api.feedmcp.com"
HEADERS = {
    "Authorization": f"Bearer {os.environ['FEEDMCP_API_KEY']}",
    "X-Max-Price": "0.006",              # Hard per-call ceiling: refuses to run if price exceeds $0.006
    "Idempotency-Key": str(uuid.uuid4()) # Safe retries: never billed twice within 24 hours
}

# 1. Free catalog search (no API key needed)
endpoints = requests.get(f"{API}/v1/catalog/search", params={"q": "youtube transcript"}).json()

# 2. Fetch YouTube video comments ($0.002/page; $0.00 on error or 404)
res = requests.get(
    f"{API}/v1/youtube/videos/comments/list",
    params={"id": "dQw4w9WgXcQ"},
    headers=HEADERS,
    timeout=20,
).json()
print(res["meta"]["billing"], len(res["data"]["items"]))
```

---

## Commercial Use, Compliance & Links

- **Public-only data**: FeedMCP reads publicly visible pages only—no personal account logins, cookies, private messages, or login-walled scraping.
- **Live health & latency**: [https://feedmcp.com/status/](https://feedmcp.com/status/)
- **Terms of Service & Acceptable Use**: [Terms](https://feedmcp.com/terms/) · [Acceptable Use](https://feedmcp.com/acceptable-use/) · [Privacy](https://feedmcp.com/privacy/)
- **Comparisons**:
  - [Hosted Social Media MCP Servers Compared (2026)](https://feedmcp.com/compare/western-social-media-mcp-servers/)
  - [YouTube Data API Alternatives (Quota & Transcripts)](https://feedmcp.com/compare/youtube-data-api-alternatives/)
  - [Instagram Public Data APIs Without Creator OAuth](https://feedmcp.com/compare/instagram-public-data-api/)
  - [Commercial TikTok Data APIs vs Research API](https://feedmcp.com/compare/tiktok-commercial-data-api/)
  - [X (Twitter) API Pricing: Official vs Pay-Per-Call](https://feedmcp.com/compare/x-twitter-data-api/)
