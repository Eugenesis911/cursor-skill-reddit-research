---
name: reddit-research
description: Conduct deep Reddit market research using 9 structured protocols — ICP pain points, voice of customer (100 quotes), pain audit, subreddit mapping, competitor intelligence, SEO intent, paid ads signals, content strategy hooks, ICP profiling. Uses ScrapeCreators MCP for live Reddit data. Use this skill whenever the user asks for Reddit research, market research, ICP discovery, voice of customer analysis, customer pain points, competitor analysis on Reddit, subreddit mapping, audience research, customer quotes mining, VoC research, Reddit scraping for marketing, or any variation like "исследуй Reddit", "ресёрч на Reddit", "найди боли аудитории", "голос клиента", "pain points из Reddit", "что люди говорят на Reddit", "Reddit VoC", "customer research", "audience intelligence". Also trigger when any marketing agent (Brand, SEO, Ads, Content) needs Reddit data as input before generating strategy.
---

# Reddit Market Research Engine

9 structured protocols for extracting real customer intelligence from Reddit. Each protocol targets a specific research need — from quick ICP pain discovery to building full customer profiles from verbatim data.

## Why Reddit matters

- 71% of users research products on Reddit after seeing an ad
- 88% of Reddit users made a purchase based on platform information
- Reddit is source #1 in AI-generated answers (40% of citations, Semrush 2025)
- Unfiltered, anonymous speech — no marketing language, just real opinions
- Free focus group at scale

## Critical rules

1. **All search queries — English only.** Reddit is English-first. Russian queries return nothing.
2. **Never fabricate quotes.** If you can't find a real one, say so explicitly.
3. **Always cite source:** subreddit + approximate date for every quote.
4. **Freshness check:** data older than 18 months — background patterns only, not primary evidence.
5. **Verbatim means verbatim.** Keep slang, typos, emotions. Don't rephrase.
6. **Pattern = 3+ subreddits.** One thread is not representative.
7. **Upvotes = signal strength.** High-upvote comments resonate more.
8. **Report credits** after every ScrapeCreators MCP call.

## Protocol selection guide

Read the relevant reference file based on which protocol you need.

| # | Protocol | Best for | Reference file |
|---|----------|----------|----------------|
| 1 | ICP Pain Points + VoC | Starting point for any research | `references/protocols-1-5.md` § Protocol 1 |
| 2 | Deep VoC (100 quotes) | Brand Agent, Content Strategy — deep language mining | `references/protocols-1-5.md` § Protocol 2 |
| 3 | Pain Audit Table | Research Agent — structured pain database | `references/protocols-1-5.md` § Protocol 3 |
| 4 | Subreddit Discovery & Mapping | First step before any other protocol | `references/protocols-1-5.md` § Protocol 4 |
| 5 | Competitor Intelligence | Brand, Meta Ads, Google Ads agents | `references/protocols-1-5.md` § Protocol 5 |
| 6 | SEO Intent Research | SEO Agent — semantic core + content plan | `references/protocols-6-9.md` § Protocol 6 |
| 7 | Paid Ads Audience Signals | Meta Ads, Google Ads agents | `references/protocols-6-9.md` § Protocol 7 |
| 8 | Content Strategy Hooks | Content Strategy Agent | `references/protocols-6-9.md` § Protocol 8 |
| 9 | ICP Profiles (5-6 portraits) | Brand, Research agents — after protocols 1-3 | `references/protocols-6-9.md` § Protocol 9 |

For post-research synthesis prompts and search operator cheatsheet, read `references/synthesis-and-cheatsheet.md`.

## Execution workflow

### Step 1 — Collect inputs

Before running any protocol, gather from the user:
- **Business description** (product/service)
- **ICP** (ideal customer profile)
- **Problem being solved** (core offer)
- **Competitors** (if known)
- **Website/social URLs** (if available)
- **Which protocol(s)** to run (or recommend based on their goal)

### Step 2 — Data collection via ScrapeCreators MCP

Use ScrapeCreators MCP server for live Reddit data. Default server identifier in Cursor is often `user-ScrapeCreators` — check your MCP config and use your actual server name. Read `references/scrapecreators-reddit-api.md` for the full API reference before making calls.

**Available Reddit endpoints via MCP:**

| Tool | What it does | Key params |
|------|-------------|------------|
| `reddit_search` | Search Reddit for posts | `query`, `sort`, `timeframe`, `trim` |
| `reddit_post_comments` | Get comments from a post | `url` or `post_id` |
| `reddit_subreddit_details` | Subreddit info + stats | `subreddit` (case-sensitive!) or `url` |
| `reddit_subreddit_posts` | Posts from a subreddit | `subreddit`, `sort`, `timeframe` |
| `reddit_ads` | Active Reddit ads | — |
| `reddit_ad` | Single ad details | `ad_id` |
| `reddit_ads_search` | Search Reddit ads | `query`, `industries`, `budgets`, `formats` |

**MCP call strategy for each protocol:**

1. **Subreddit discovery** (Protocol 4): Use `reddit_search` with niche keywords → extract unique subreddits from results → use `reddit_subreddit_details` for each to get subscriber counts and descriptions.

2. **Pain mining** (Protocols 1-3): Use `reddit_search` with signal phrases ("I wish there was", "frustrated with", "alternative to") → for high-engagement posts, use `reddit_post_comments` to get full comment threads with verbatim quotes.

3. **Competitor intel** (Protocol 5): Use `reddit_search` with "[competitor] review", "[competitor] vs", "switched from [competitor]" → drill into comments for pain/praise quotes.

4. **SEO intent** (Protocol 6): Use `reddit_search` with "how do I", "what is the best", "should I" queries in the niche → extract real question patterns.

5. **Ad intelligence** (Protocol 7): Use `reddit_ads_search` with niche keywords → analyze what competitors are running, their messaging, and audience signals.

6. **Content hooks** (Protocol 8): Use `reddit_subreddit_posts` sorted by `top` → analyze what gets high engagement → extract opening lines as hooks.

**Credit tracking:** After each MCP call, report `Credits used: <N>`. At end of research, report total credits spent.

### Step 3 — Fallback (when MCP is unavailable)

If ScrapeCreators MCP is down or errored:
1. Use web search tools to query `site:reddit.com` with relevant keywords
2. Use `WebFetch` to scrape individual Reddit threads
3. Explicitly tell the user that live API data is unavailable and results may be less comprehensive

### Step 4 — Run the protocol

Read the appropriate reference file and follow the protocol template exactly. Fill in the user's business context into the template placeholders.

### Step 5 — Synthesis

After raw data collection, run one or more synthesis prompts from `references/synthesis-and-cheatsheet.md`:
- **Pain Clustering** — group and rank pains
- **Marketing Angles** — generate 7 angles from data
- **GTM Messaging** — hero message + pain statements + objection handlers

### Step 6 — Output

Save research results as a markdown file in the user's specified directory. If no directory specified, save in the current workspace under `research/reddit-research-[date].md`.

**Output structure:**
```
# Reddit Research: [Business Name]
## Date: [date]
## Protocol(s) used: [list]

## Research Inputs
- Business: ...
- ICP: ...
- Competitors: ...

## [Protocol-specific output sections]

## Synthesis
[Pain clusters / Marketing angles / GTM messaging]

## Data Quality Notes
- Total posts analyzed: N
- Total comments analyzed: N
- Subreddits covered: [list]
- ScrapeCreators credits used: N
- Data freshness: [date range]
```

## Multi-protocol workflows

Common research sequences for different agent types:

**Full research (Brand Agent):** Protocol 4 → 1 → 2 → 5 → 9
**SEO research:** Protocol 4 → 6 → 3
**Paid ads research:** Protocol 4 → 7 → 5
**Content strategy:** Protocol 4 → 8 → 2
**Quick ICP validation:** Protocol 4 → 1

When running multiple protocols, reuse subreddit mapping from Protocol 4 across all subsequent protocols.

## Guardrails

- Only extract publicly available data.
- AI can hallucinate Reddit quotes — flag this risk to the user, especially for Protocol 2 (100 quotes). Top-10 quotes should be verified via direct thread links when possible.
- Never claim data freshness without timestamp evidence.
- If MCP auth fails, report the exact blocker and ask the user to check ScrapeCreators API key.
- Trends change — verify tactic relevance for 2026.
