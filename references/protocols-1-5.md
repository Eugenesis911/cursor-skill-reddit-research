# Protocols 1–5

## Table of contents
- [Protocol 1 — ICP Pain Points + Voice of Customer](#protocol-1)
- [Protocol 2 — Deep Voice of Customer (100 quotes)](#protocol-2)
- [Protocol 3 — Pain Audit Table](#protocol-3)
- [Protocol 4 — Subreddit Discovery & Mapping](#protocol-4)
- [Protocol 5 — Competitor Intelligence](#protocol-5)

---

<a id="protocol-1"></a>
## Protocol 1 — ICP Pain Points + Voice of Customer (базовый)

**Source:** growth marketing practice, enhanced version.
**When:** starting point for any agent that needs business context.

### ScrapeCreators MCP calls

1. `reddit_search` — query: niche keywords, pain phrases. Sort: `relevance`, timeframe: `year`.
2. For top results → `reddit_post_comments` to get verbatim quotes from comment threads.
3. `reddit_subreddit_details` for each discovered subreddit.

### Template

```
I'm researching the market for the following business:

BUSINESS: [business description, product/service]
ICP (Ideal Customer Profile): [target customer description]
PROBLEM WE SOLVE: [core offer]
WEBSITE/LINKS: [client URLs]

Task: Conduct deep Reddit research.

STEP 1: Find 5–8 relevant subreddits where our ICP lives.
For each subreddit provide:
- Name and URL
- Why it's relevant
- Approximate community size

STEP 2: In each subreddit find posts and comments related to:
- ICP pains and problems
- Complaints about current solutions/competitors
- Questions like "how do I X", "why doesn't Y work"
- Discussions of alternatives and comparisons

STEP 3: Output in this format:

**5 STRONG MARKETING ANGLES:**
Each angle = specific emotion or trigger for ads/content.

**5 KEY PAINS:**
Each pain = specific problem with explanation of why it's critical for ICP.

**10 VERBATIM QUOTES:**
Real Reddit words — unedited, with subreddit and context.
Format: "[quote]" — u/username, r/subreddit

**ICP LANGUAGE & TERMINOLOGY:**
Words, phrases, jargon the audience uses — for copywriting.

**OBJECTIONS & PITFALLS:**
What stops people from buying? What they tried and why it failed?
```

---

<a id="protocol-2"></a>
## Protocol 2 — Deep Voice of Customer (100 quotes)

**Source:** Alin Dragu (Write With AI), adapted.
**When:** Brand Agent, Content Strategy Agent — for deep audience language understanding.
**Requires:** Deep Research mode (Perplexity, ChatGPT, Gemini) or ScrapeCreators MCP for bulk data.

> **WARNING:** AI can hallucinate Reddit quotes. Always verify top-10 quotes via direct thread links before using in strategy.

### ScrapeCreators MCP calls

1. `reddit_search` with specific signal phrases for each of the 5 categories (see below).
2. Multiple paginated calls using `after` parameter to collect volume.
3. `reddit_post_comments` for posts with high engagement to mine comment-level quotes.

### Template

```
Business context:
- Product/service: [description]
- ICP: [description]
- Problems the product solves: [list]

Task: Collect 100 real verbatim quotes from Reddit from the past 6–12 months.
Search in relevant subreddits for this ICP.

Distribute quotes across 5 categories (20 each):

1. FEARS
   What does our ICP fear? What do they want to avoid?
   Key phrases: "I'm scared", "I'm worried", "what if", "I don't want"

2. FRUSTRATIONS
   What annoys them right now? What doesn't work?
   Key phrases: "I'm so tired of", "why is it so hard", "I hate that", "ugh"

3. WANTS & DREAMS
   What do they want? What does success look like?
   Key phrases: "I wish", "I want", "I need", "dream", "finally"

4. BELIEFS & FALSE BELIEFS
   What do they believe? What misconceptions do they have?
   Key phrases: "I thought", "I believed", "everyone says", "they told me"

5. WINS & JOYS
   What makes them happy? What do they consider a victory?
   Key phrases: "finally worked", "game changer", "so happy", "best decision"

Format for each quote:
"[verbatim text — keep slang, typos, emotions]"
— r/subreddit_name | ~[date/period]

After 100 quotes, generate:
- ICP persona based ONLY on these quotes (no fabrication)
- 5 most frequently used phrases for copywriting
- 3 core beliefs to break or confirm
```

---

<a id="protocol-3"></a>
## Protocol 3 — Pain Audit Table

**Source:** Samy Chouaf (LinkedIn), structured.
**When:** Research Agent — creates a pain database passed to all other agents.

### ScrapeCreators MCP calls

1. `reddit_search` with each signal phrase below as a separate query.
2. Use `trim: true` to reduce response size when scanning for patterns.
3. `reddit_post_comments` for posts with high upvote ratios to capture community-validated pains.

### Template

```
For business [description], conduct Reddit research and fill the pain table.

SEARCH PHRASES FOR REDDIT (search verbatim):
- "I wish there was"
- "Does anyone else [problem]"
- "Why is there no"
- "Better alternative to [competitor]"
- "Is there a way to automate"
- "I'm so frustrated with"
- "Anyone else struggling with"
- "How do you deal with"
- "I've tried everything"
- "What am I doing wrong"

TABLE FORMAT:

| Subreddit | Verbatim Quote | User Role/Type | Pain Category | Upvotes |
|-----------|----------------|----------------|---------------|---------|
| r/... | "..." | [who wrote it] | [pain type] | [count] |

Collect minimum 30 rows.

After the table:
- Top-5 pains by mention frequency
- Top-3 pain categories by emotional intensity (strongest impact)
- Patterns: which pains repeat across different subreddits?
```

---

<a id="protocol-4"></a>
## Protocol 4 — Subreddit Discovery & Mapping

**Source:** aiblewmymind.substack.com + custom development.
**When:** first step before any other protocol — build the community map.

### ScrapeCreators MCP calls

1. `reddit_search` with broad niche keywords → extract unique subreddit names from results.
2. `reddit_subreddit_details` for each discovered subreddit (note: `subreddit` param is case-sensitive!).
3. `reddit_subreddit_posts` with sort `top` + timeframe `month` to assess content types.

### Template

```
I need to conduct Reddit research for a business in niche: [niche]
ICP: [description]
Market: [US/other region]

Step 1 — Subreddit map:

Find and classify relevant subreddits by category:

DIRECT (where ICP lives):
- Subreddits where our ICP asks questions and discusses problems

NICHE (where our topic is discussed):
- Subreddits dedicated to our industry, product category

COMPETITIVE (where competitors are discussed):
- Subreddits mentioning alternative solutions

ADJACENT (where ICP spends time):
- Lifestyle, professional, hobby subreddits of the ICP

For each subreddit provide:
- Size (subscriber count)
- Activity (posts/day)
- Tone (friendly / skeptical / expert)
- Top-3 content types that perform well

Step 2 — Search keywords for subreddit mining:
Create a list of 20+ search queries that will yield relevant threads.
Include: problems, alternatives, comparisons, complaints, questions.

Step 3 — Priority matrix:
Rank subreddits by priority (high / medium / low) with justification.
```

---

<a id="protocol-5"></a>
## Protocol 5 — Competitor Intelligence

**Source:** r/ChatGPTPromptGenius community + custom development.
**When:** Brand Agent, Meta Ads Agent, Google Ads Agent.

### ScrapeCreators MCP calls

1. `reddit_search` for each competitor: `"[competitor] review"`, `"[competitor] vs"`, `"switched from [competitor]"`, `"alternatives to [competitor]"`.
2. `reddit_post_comments` on high-engagement competitor threads.
3. `reddit_ads_search` with competitor names to see their Reddit ad creative and messaging.

### Template

```
You are a team of three experts:
1. Competitive intelligence analyst (ex-McKinsey, 15 years experience)
2. Positioning strategist, launched 50+ brands
3. Differentiation specialist, knows how to find positioning gaps

Context:
- Our business: [description]
- Main competitors: [list]
- Our market: [location / niche]

Task: Conduct Reddit competitor research.

STEP 1 — Find competitor threads:
Search Reddit for:
- "[competitor] review"
- "[competitor] vs [competitor]"
- "[competitor] problems" / "[competitor] issues"
- "alternatives to [competitor]"
- "[competitor] worth it?"
- "switched from [competitor]"

STEP 2 — For each competitor identify:
□ Top-3 complaints (what customers hate)
□ Top-3 praises (what they value)
□ Why they leave (switching reasons)
□ Who they DON'T suit (anti-portrait)
□ Price objections

STEP 3 — Identify positioning gaps:
What competitors DON'T do that can be claimed?
Which audience segments are underserved?
What tone/approach does nobody use?

STEP 4 — Deliver:
□ Battle card: our advantages vs each competitor (table)
□ 5 contrasting messages: how to position against competitors
□ Verbatim quotes from unhappy competitor customers (minimum 10)
□ Positioning gap: unclaimed market position
```
