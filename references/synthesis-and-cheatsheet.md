# Post-Research Synthesis & Search Cheatsheet

## Table of contents
- [Synthesis 1 — Pain Clustering](#synthesis-1)
- [Synthesis 2 — Marketing Angles](#synthesis-2)
- [Synthesis 3 — GTM Messaging](#synthesis-3)
- [Search Operators Cheatsheet](#cheatsheet)
- [Signal Phrases Reference](#signal-phrases)
- [Data Quality Rules](#data-rules)

---

<a id="synthesis-1"></a>
## Synthesis 1 — Pain Clustering

Use after collecting raw quotes from Protocols 1-3.

```
Here are [N] quotes from Reddit about the audience of business [description].
Task:
1. Group quotes into pain categories (Pain Clusters)
2. For each cluster: name, size (quote count), top-3 verbatim examples
3. Rank clusters by: frequency + emotional intensity
4. Highlight: which pain is most acute? Which is most common?
```

---

<a id="synthesis-2"></a>
## Synthesis 2 — Marketing Angles from data

Use to generate ad/content angles from collected research.

```
Based on Reddit research [paste data]:
Generate 7 marketing angles.

Each angle = specific emotion or situation + how our product addresses it.
Format:
ANGLE: [name]
TRIGGER: [what ICP feels/experiences]
MESSAGE: [how our product solves this]
HOOK EXAMPLE: [first line of ad/post]
VERBATIM QUOTE (source): "..."
```

---

<a id="synthesis-3"></a>
## Synthesis 3 — GTM Messaging

Use for creating messaging framework from research data.

```
Based on Reddit research, create a messaging framework:

1. HERO MESSAGE (one line that says it all):
   In customer language, not marketing speak.

2. PAIN STATEMENTS (3 opening variants for ads):
   Start with the pain ICP recognizes.

3. DREAM OUTCOME (how ICP describes success):
   Verbatim from Reddit, don't fabricate.

4. OBJECTION HANDLERS (3 main objections + responses):
   Based on real skeptical comments.

5. SOCIAL PROOF ANGLE:
   What type of proof matters to this audience?
```

---

<a id="cheatsheet"></a>
## Search Operators Cheatsheet

> All queries — **English only**.

### Google → Reddit

```
site:reddit.com "[niche]" "I wish"
site:reddit.com "[product/service]" alternatives
site:reddit.com "[competitor name]" review -"no comments"
site:reddit.com "[problem description]" "how do I"
site:reddit.com inurl:[subreddit] "[keyword]"
```

### Reddit Search (platform internal)

```
subreddit:[name] keyword:"exact phrase"
subreddit:[name] flair:[tag]
[keyword] + time filter: past year / past 6 months
intitle:"vs" OR intitle:"alternative" [product category]
author:mod OR flair:expert [niche]
```

### ScrapeCreators API query patterns

Use these as `query` parameter in `reddit_search`:

**Pain discovery:**
- `"I wish there was" [niche]`
- `"frustrated with" [product category]`
- `"anyone else struggling" [problem]`
- `"I've tried everything" [niche]`

**Competitor intel:**
- `"[competitor name] review"`
- `"[competitor] vs"`
- `"alternatives to [competitor]"`
- `"switched from [competitor]"`

**SEO intent:**
- `"how do I [niche action]"`
- `"best way to [niche action]"`
- `"what is the best [product category]"`

**Content hooks:**
- Sort `reddit_subreddit_posts` by `top` with timeframe `month`
- Look at titles with high `score` values

---

<a id="signal-phrases"></a>
## Signal Phrases Reference

Search these phrases verbatim in Reddit to find relevant threads.

| Signal type | Phrases |
|-------------|---------|
| Pain/Problem | "I'm so frustrated", "why is it so hard", "I can't figure out", "I've been struggling" |
| Desire | "I wish there was", "I need something that", "dream would be", "finally found" |
| Comparison | "vs", "better alternative to", "switched from", "used to use" |
| Objection | "too expensive", "doesn't work for me", "tried it and", "not worth it" |
| Purchase | "just bought", "worth every penny", "best investment", "game changer" |
| Question | "anyone else", "does anyone know", "is there a way", "what do you use" |

---

<a id="data-rules"></a>
## Data Quality Rules for Agents

1. **Never fabricate quotes.** If you can't find a real one, say so explicitly.
2. **Cite source** for every quote: subreddit + approximate date.
3. **Freshness check:** data older than 18 months — use only for background patterns.
4. **Ask yourself:** "Is this a real quote or did I rephrase it?" → Verbatim only.
5. **Trends change:** Reddit, TikTok, Meta algorithms update — verify tactic relevance in 2026.
6. **Don't treat one thread as representative.** Pattern = repeats in 3+ different subreddits.
7. **Upvotes = signal:** high-upvote comments → higher audience resonance.
8. **Query language — English only.** All search queries in Google, Reddit, and any tools are written in English, even if the client's business is Russian-speaking.
