# Reddit Research — Cursor Agent Skill

9 structured protocols for deep Reddit market research inside [Cursor](https://cursor.com): ICP pain points, voice of customer (100 quotes), pain audit, subreddit mapping, competitor intelligence, SEO intent, paid ads signals, content hooks, and ICP profiling.

Built for AI agents with live data via [ScrapeCreators](https://scrapecreators.com) MCP. Falls back to web search when MCP is unavailable.

## What you get

| Protocol | Output |
|----------|--------|
| 1 — ICP Pain Points + VoC | Angles, pains, 10 verbatim quotes, terminology |
| 2 — Deep VoC | 100 categorized quotes + persona |
| 3 — Pain Audit | 30+ row structured pain table |
| 4 — Subreddit Mapping | Community map + priority matrix |
| 5 — Competitor Intel | Battle cards, gaps, unhappy customer quotes |
| 6 — SEO Intent | 30+ real questions classified by intent |
| 7 — Paid Ads Signals | Psychographics, hooks, awareness mapping |
| 8 — Content Hooks | Reels/TikTok hooks, controversy topics |
| 9 — ICP Profiles | 5–6 data-backed customer portraits |

Plus 3 synthesis templates: pain clustering, marketing angles, GTM messaging.

## Installation

### Option A — Personal skill (all projects)

```bash
git clone https://github.com/Eugenesis911/cursor-skill-reddit-research.git
cp -r cursor-skill-reddit-research ~/.cursor/skills/reddit-research
```

Windows (PowerShell):

```powershell
git clone https://github.com/Eugenesis911/cursor-skill-reddit-research.git
Copy-Item -Recurse cursor-skill-reddit-research "$env:USERPROFILE\.cursor\skills\reddit-research"
```

### Option B — Project skill (team repo)

```bash
mkdir -p .cursor/skills
git submodule add https://github.com/Eugenesis911/cursor-skill-reddit-research.git .cursor/skills/reddit-research
```

Or copy the folder into `.cursor/skills/reddit-research/` in your project.

## ScrapeCreators MCP setup (recommended)

Live Reddit data requires the ScrapeCreators MCP server in Cursor.

1. Sign up at [scrapecreators.com](https://scrapecreators.com) and get an API key.
2. Add ScrapeCreators MCP in Cursor: **Settings → MCP → Add server**.
3. Note your MCP server identifier (e.g. `user-ScrapeCreators` in `~/.cursor/mcp.json`).
4. If your server name differs from `user-ScrapeCreators`, update the reference in `SKILL.md` and `references/scrapecreators-reddit-api.md`.

Each Reddit API call costs 1 ScrapeCreators credit. The skill tracks and reports credit usage.

### Without MCP

The skill still works via `site:reddit.com` web search and direct thread fetching — less structured, but protocols and templates remain valid.

## Usage

In Cursor Agent chat, reference the skill:

```
@reddit-research

Business: [your product]
ICP: [target customer]
Run Protocol 4 → 1 for quick ICP validation
```

Or invoke by intent — the skill auto-triggers on phrases like "Reddit research", "voice of customer", "pain points from Reddit", "исследуй Reddit", etc.

### Common workflows

| Goal | Protocol sequence |
|------|-------------------|
| Full brand research | 4 → 1 → 2 → 5 → 9 |
| SEO content plan | 4 → 6 → 3 |
| Paid ads setup | 4 → 7 → 5 |
| Content strategy | 4 → 8 → 2 |
| Quick ICP check | 4 → 1 |

## Repository structure

```
reddit-research/
├── SKILL.md                          # Main skill (agent reads this)
├── references/
│   ├── protocols-1-5.md              # Protocols 1–5 templates
│   ├── protocols-6-9.md              # Protocols 6–9 templates
│   ├── scrapecreators-reddit-api.md  # MCP API reference
│   └── synthesis-and-cheatsheet.md   # Synthesis prompts + search ops
├── examples/
│   └── sample-prompt.md              # Example invocation
├── LICENSE
└── README.md
```

## Critical rules (built into the skill)

- All search queries — **English only** (Reddit is English-first)
- **Never fabricate quotes** — verbatim only, with subreddit + date
- Pattern = repeats in **3+ subreddits**
- Data older than 18 months = background only
- Report ScrapeCreators credits after each MCP call

## Attributions

Protocol templates adapted from:

- Growth marketing practice (Protocol 1)
- [Alin Dragu / Write With AI](https://writewithai.substack.com) — 100 quotes framework (Protocol 2)
- Samy Chouaf — Pain Audit Table (Protocol 3)
- [aiblewmymind.substack.com](https://aiblewmymind.substack.com) — Subreddit mapping (Protocol 4)
- r/ChatGPTPromptGenius community — Competitor intel (Protocol 5)

## License

MIT — see [LICENSE](LICENSE).

## Contributing

PRs welcome: new signal phrases, protocol refinements, MCP provider adapters, translated trigger terms.
