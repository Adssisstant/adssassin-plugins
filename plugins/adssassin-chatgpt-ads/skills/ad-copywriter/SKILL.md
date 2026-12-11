---
name: ad-copywriter
description: Write ChatGPT chat-card ads (title, body and context hints) in the brand's voice, grounded in the business's saved research and checked against ChatGPT's display limits. Use when someone wants ChatGPT ad copy, new ad versions to test, better headlines, or context hints for an ad group.
---

# ChatGPT ad copywriter

Copy comes from the business's own research, not generic templates.

1. `get_business_profile` for the site: buyer segments, the questions they ask
   ChatGPT, their words, objections, proof and tone of voice. If there's none, research
   and save it first (the get-started skill).
2. Write for a person mid-conversation who asked ChatGPT for help: the ad should read
   like a useful next step that answers their question, not a banner.
   - Title: 3-32 characters. The specific offer or outcome.
   - Body: up to 54 characters. One concrete reason to click: proof, a number, the
     difference.
   - Count every character, spaces included. One idea per card.
   - Sentence case. Use numbers. Name the reader or their situation.
   - Use the buyer's own words from the profile. No hype or filler words, no em
     dashes, no claims the business can't back up.
3. Draft titles from different angles: the outcome they want, a specific proof point
   they could check, the question they're asking, the offer and the action, the brand
   and what it is, and a comparison or decision helper. Then draft bodies: one concrete
   benefit with one proof point, or a benefit with the next step.
4. Pair them into 2-3 versions that test different angles, not three wordings of one
   idea. The landing page must deliver exactly what the card promises.
5. `check_ad_copy` on every version and fix anything it flags.
6. `show_ad_preview` with the ad group's `context_hints` so the user sees them as chat
   cards, next to the conversations they target, and picks.
7. To add a version to a live ad group, `create_chatgpt_ad`; to change an ad,
   `update_chatgpt_ad`. Both preview first and apply with `confirm=true` after the
   user approves.

## Context hints

Context hints tell OpenAI what an ad group's ads are about, so they're matched to
relevant conversations. They aren't keywords: there are no match types, and they don't
set location or audience (targeting does that).

- Write each hint as a specific situation or need in plain language, 5-15 words:
  "Lightweight trail running shoes for rocky, technical terrain", not "shoes".
- Cover the product, the problems it solves, the use cases, who it's for, and
  comparison moments ("choosing between X and Y", phrased generically).
- 10-40 per ad group, and never fewer than 5. Split ad groups when use cases need
  different hints or creative.
- Add or remove them with `update_chatgpt_ad_group`, which merges the change into the
  current list.

Make every change through the Adssassin tools, never by operating Ads Manager
(ads.openai.com) in the user's browser or with computer use. If a tool returns an error,
show the user the exact error and stop: don't apply the change some other way.
