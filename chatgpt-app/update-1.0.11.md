# Update 1.0.11: listing copy and a performance-review skill

1.0.10 is live. 1.0.11 changes listing text and adds one skill. Tools, MCP server, name, subtitle, icon,
links, default prompts and review test cases are unchanged.

| Field | 1.0.10 | 1.0.11 |
|---|---|---|
| `version` | 1.0.10 | **1.0.11** |
| `keywords` | 11, hyphenated (`google-ads`, `ppc`...) | **25** in the words people search with: "google ads audit", "wasted ad spend", "cpa", "roas", "conversion tracking", "adwords"... |
| `longDescription` | Opens with what the app does, then feature sections | Same opening, then **"Ask things like:"** with 7 example requests in the user's words, and a line naming the **built-in skills**. The feature sections after it are unchanged. |
| `capabilities` | "Compare date ranges and explain performance changes" | **"Weekly performance reviews that explain what changed and why"** (the other 11 unchanged) |
| Skills | google-ads, google-ads-audit, wasted-spend-sweep, build-search-campaign, rsa-copywriter | **+ performance-review** (`name`: Performance Review, as in 1.0.10) |

Why: ChatGPT repeats a listing's own words when it recommends a plugin (it described Windsor.ai and
Supermetrics in their listings' terms), and the top Google Ads listings give example requests and name their
workflows. The example requests are the jobs people actually bring to the app (PostHog, last 30 days: audits,
wasted-spend reviews, campaign reports, conversion tracking). The performance review is the most common
recurring request ("how did we do this week, and why?") and had no skill.

The performance-review skill only reads: `list_accounts`, `compare_periods`, `get_change_history`,
`get_search_terms`, `get_impression_share`, `get_conversion_breakdown`. Any change it leads to goes through
the existing preview-then-approve tools.

Listing rules kept: no prices, no comparisons or other plugins named, no claim of affiliation with Google or
OpenAI.

## Build the ZIP

```
cd chatgpt-app/plugin-bundle && zip -r -X ../adssassin-plugin-submission-1.0.11.zip plugin.json mcp.json skills assets
```

## Steps

1. **Metadata & Skills → Create draft from ZIP** with `adssassin-plugin-submission-1.0.11.zip`. Check the findings.
2. Check the dashboard lists six skills, with "Performance Review" among them.
3. Reviewer note:

> This version updates the listing copy and adds one skill. The long description now includes example requests
> and names the built-in skills, the keywords are rewritten, and one capability line is reworded. The new
> Performance Review skill guides a weekly or monthly review of what changed in the account, using existing
> read-only tools (list_accounts, compare_periods, get_change_history, get_search_terms, get_impression_share,
> get_conversion_breakdown). Tools, MCP server, name, icon, links and test cases are unchanged from 1.0.10.

4. After approval, run the golden prompt set (`golden-prompts.md`) in a fresh chat, plus:
   "How did my Google Ads do this week compared with last week?" (expected: compare_periods, via the
   Performance Review skill).
