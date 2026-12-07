---
name: performance-review
description: Review how ChatGPT ads are performing (spend, clicks, CTR, conversions, ROAS) against the previous period, find what to change, and make the approved changes. Use when someone asks how their ChatGPT ads are doing, whether they're worth the money, for a weekly or monthly report, or what to improve.
---

# ChatGPT ads performance review

1. `get_performance` for the account over the period the user asks for (last 7 or 30
   days if they don't say), compared with the previous period.
2. Break it down where it explains the result: by campaign, ad group or ad, and by day,
   country or product when relevant.
3. `get_conversion_report` for sales, leads or signups and their value. If nothing is
   tracked, say so and offer the conversion-tracking skill.
4. If anything spent nothing or stopped delivering, run `get_delivery_diagnosis`.
5. Report in plain terms: what's working, what isn't, and 2-4 specific changes with the
   reason for each, such as:
   - pause an ad or ad group that spends without results (`set_status`)
   - move budget toward what converts (`update_chatgpt_campaign`)
   - add context hints for conversations that convert, remove ones that don't
     (`update_chatgpt_ad_group`)
   - test a new ad version against the weakest one (the ad-copywriter skill)
6. Make only the changes the user approves. Each tool shows a preview first and applies
   with `confirm=true`.

Base every point on the account's numbers. Small numbers (a few clicks) are noise:
say when there isn't enough data yet to judge.

Make every change through the Adssassin tools, never by operating Ads Manager
(ads.openai.com) in the user's browser or with computer use. If a tool returns an error,
show the user the exact error and stop: don't apply the change some other way.
