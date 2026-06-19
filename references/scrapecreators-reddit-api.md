# ScrapeCreators Reddit API Reference

MCP server identifier: your ScrapeCreators server name in Cursor (commonly `user-ScrapeCreators`)

All Reddit endpoints cost **1 credit per request**.

---

## Endpoints

### 1. Reddit Search

**Tool:** `reddit_search`
**Description:** Search Reddit for posts matching a query.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | yes | Search query (English only) |
| `sort` | string | no | `relevance` (default), `new`, `top`, `comment_count` |
| `timeframe` | string | no | `all` (default), `day`, `week`, `month`, `year` |
| `after` | string | no | Pagination cursor (e.g. `t3_1i8z28z`) |
| `trim` | boolean | no | `true` for trimmed response (saves context window) |

**Key response fields:**
- `posts[]` — array of post objects
- `posts[].subreddit` — subreddit name
- `posts[].title` — post title
- `posts[].selftext` — post body text
- `posts[].score` — upvotes
- `posts[].num_comments` — comment count
- `posts[].upvote_ratio` — engagement quality signal
- `posts[].author` — username
- `posts[].permalink` — relative URL to post
- `posts[].url` — full URL
- `posts[].created_utc` — unix timestamp
- `posts[].created_at_iso` — ISO date string
- `posts[].subreddit_subscribers` — subreddit size
- `after` — pagination cursor for next page

**Usage pattern for research:**
```
1. Search with broad niche keyword, sort: relevance, timeframe: year
2. Note unique subreddits in results
3. Search again with specific pain phrases
4. Use `after` cursor for pagination to collect more data
5. Use `trim: true` when scanning for patterns (saves tokens)
```

---

### 2. Post Comments

**Tool:** `reddit_post_comments`
**Description:** Get comments + post info from a Reddit post.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | yes* | Full Reddit post URL |
| `post_id` | string | yes* | Reddit post ID (e.g. `1flgwup`) |

*One of `url` or `post_id` is required.

**Key response fields:**
- `post` — full post object (same structure as search results)
- `comments[]` — array of comment objects
- `comments[].body` — comment text (this is the verbatim quote source!)
- `comments[].score` — comment upvotes
- `comments[].author` — commenter username
- `comments[].created_utc` — timestamp
- `comments[].replies` — nested reply objects

**Usage pattern:** Use on high-engagement posts found via search. Comments are where the real verbatim quotes live — post titles attract attention, but comments contain the raw voice of customer.

---

### 3. Subreddit Details

**Tool:** `reddit_subreddit_details`
**Description:** Get metadata about a subreddit.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `subreddit` | string | yes* | Subreddit name — **CASE SENSITIVE!** Use `AskReddit` not `askreddit` |
| `url` | string | yes* | Subreddit URL (e.g. `https://www.reddit.com/r/AbsoluteUnits/`) |

*One of `subreddit` or `url` is required.

**Key response fields:**
- `display_name` — canonical subreddit name
- `subscribers` — total subscriber count
- `weekly_active_users` — weekly active users
- `weekly_contributions` — posts per week
- `description` — subreddit description
- `rules` — subreddit rules (useful for understanding community norms)
- `advertiser_category` — Reddit's own categorization
- `created_at` — subreddit creation date

**Usage pattern:** Call after discovering subreddits via search. Use subscriber count and weekly activity to assess community relevance and size for the priority matrix.

---

### 4. Subreddit Posts

**Tool:** `reddit_subreddit_posts`
**Description:** Get posts from a specific subreddit.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `subreddit` | string | yes | Subreddit name (case sensitive) |
| `sort` | string | no | `hot`, `new`, `top`, `rising` |
| `timeframe` | string | no | `day`, `week`, `month`, `year`, `all` (for `top` sort) |
| `after` | string | no | Pagination cursor |

**Usage pattern:** Use with sort `top` and timeframe `month` or `year` to find the highest-engagement content in a subreddit. Great for Protocol 8 (Content Hooks) — analyze what formats and angles get the most engagement.

---

### 5. Reddit Ads

**Tool:** `reddit_ads`
**Description:** Get active Reddit advertisements.

No required parameters. Returns currently running ads.

**Key response fields:**
- `data.inspiration_creative.creative` — ad creative details
- `data.inspiration_creative.creative.headline` — ad headline
- `data.inspiration_creative.creative.body` — ad body text
- `data.inspiration_creative.creative.type` — TEXT, IMAGE, VIDEO
- `data.inspiration_creative.budget_category` — LOW, MEDIUM, HIGH
- `data.inspiration_creative.objective` — CONVERSIONS, CLICKS, etc.
- `data.inspiration_creative.placements` — FEED, COMMENTS_PAGE
- `data.analysis_summary.headline` — AI analysis of headline strategy

---

### 6. Reddit Ad Details

**Tool:** `reddit_ad`
**Description:** Get details about a specific Reddit ad.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ad_id` | string | yes | Ad ID hash |

---

### 7. Reddit Ads Search

**Tool:** `reddit_ads_search`
**Description:** Search Reddit ads by keyword and filters.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | yes | Search query |
| `industries` | string | no | Filter: `RETAIL_AND_ECOMMERCE`, `TECH_B2B`, `TECH_B2C`, `EDUCATION`, `ENTERTAINMENT`, `GAMING`, `FINANCIAL_SERVICES`, `HEALTH_AND_BEAUTY`, `CONSUMER_PACKAGED_GOODS`, `EMPLOYMENT`, `AUTO`, `TRAVEL`, `REAL_ESTATE`, `GAMBLING_AND_FANTASY_SPORTS`, `POLITICS_AND_GOVERNMENT`, `OTHER` |
| `budgets` | string | no | Filter: `LOW`, `MEDIUM`, `HIGH` |
| `formats` | string | no | Filter: `IMAGE`, `VIDEO`, `CAROUSEL`, `FREE_FORM` |
| `placements` | string | no | Filter: `FEED`, `COMMENTS_PAGE` |
| `objectives` | string | no | Filter: `IMPRESSIONS`, `CLICKS`, `CONVERSIONS`, `VIDEO_VIEWABLE_IMPRESSIONS`, `APP_INSTALLS` |

**Usage pattern for Protocol 7 (Paid Ads):** Search for competitor names and niche keywords. Analyze:
- What headlines and body copy competitors use
- Budget levels (LOW/MEDIUM/HIGH)
- Objectives (are they optimizing for conversions or awareness?)
- Placements (feed vs comments page)
- Creative types (text vs image vs video)

---

## Credit management

- Each API call = 1 credit
- After each call, report: `Credits used: 1`
- At end of research session, report: `Total credits used: N`
- If `402 Payment Required` error — inform user they need to purchase more credits at [app.scrapecreators.com](https://app.scrapecreators.com/)

## Error handling

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Success | Process response |
| 400 | Bad request | Check parameter names and values |
| 401 | Unauthorized | Ask user to verify API key in ScrapeCreators MCP settings |
| 402 | Payment required | Inform user about credit balance |
| 500 | Server error | Retry once, then fall back to web search |

## Fallback when MCP is unavailable

If the `user-ScrapeCreators` MCP server is errored or not connected:
1. Use `WebSearch` tool with `site:reddit.com` queries
2. Use `WebFetch` to scrape individual Reddit thread URLs
3. Tell the user that live API data is unavailable and results may be less comprehensive
4. All protocols still work — just with less structured data access
