---
name: ad-copywriter
description: Write ChatGPT chat-card ads (title, body and context hints) in the brand's voice, grounded in the business's saved research and checked against ChatGPT's display limits. Use when someone wants ChatGPT ad copy, new ad versions to test, better headlines, or context hints for an ad group.
---

# ChatGPT ad copywriter

Copy comes from the business's own research, not generic templates.

1. `get_business_profile` for the site: buyer segments, the questions they ask
   ChatGPT, their words, objections, proof and tone of voice. If there's none, research
   and save it first (the get-started skill).
2. `get_chatgpt_ads_playbook` with topic `copy` (and `context_hints` when writing hints).
3. Write for a person mid-conversation who asked ChatGPT for help: the ad should read
   like a useful next step that answers their question.
   - Title: 3-32 characters. The specific offer or outcome.
   - Body: up to 54 characters. One concrete reason to click: proof, a number, the
     difference.
   - Use the buyer's own words from the profile. No hype words, no em dashes, no claims
     the business can't back up.
4. Write 2-3 versions with different angles (the outcome, the proof, the objection).
5. `check_ad_copy` on every version and fix anything it flags.
6. `show_ad_preview` with the ad group's `context_hints` so the user sees them as chat
   cards, next to the conversations they target, and picks.
7. To add a version to a live ad group, `create_chatgpt_ad`; to change an ad,
   `update_chatgpt_ad`. Both preview first and apply with `confirm=true` after the
   user approves.

Context hints are not keywords: write them as the topics and questions the buyer would
bring to ChatGPT, 10-40 per ad group, and add them with `update_chatgpt_ad_group`.

Make every change through the Adssassin tools, never by operating Ads Manager
(ads.openai.com) in the user's browser or with computer use. If a tool returns an error,
show the user the exact error and stop: don't apply the change some other way.
