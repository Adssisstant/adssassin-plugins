---
name: fix-delivery
description: Find out why ChatGPT ads aren't showing, spending or getting impressions, and fix it with approved changes. Use when someone says their ads aren't running, aren't showing, have no impressions, were rejected, or are stuck in review.
---

# Fix ChatGPT ads that aren't delivering

1. `get_delivery_diagnosis` for the account or the campaign the user means. It checks
   what can stop delivery, top to bottom: account and brand review, campaign status,
   schedule and budget, ad group status and low bids, each ad's review (with rejection
   reasons), and the serving issues OpenAI reports.
2. Look closer where it points:
   - A rejected or flagged ad: `get_chatgpt_ad` for the reasons, and `check_landing_page`
     when the landing page is the problem.
   - Nothing in the account serving: `get_account_controls`, which shows whether the
     whole account is paused or held by an account-wide spend limit.
   - Something changed recently: `get_change_history`.
3. Explain each blocker in one line with its fix, most important first.
4. Make the fixes the user approves, each previewed first and applied with
   `confirm=true`: `set_status` to activate, `update_chatgpt_campaign` for budget or
   dates, `set_targeting` for locations, `update_chatgpt_ad_group` for hints or bids,
   `update_chatgpt_ad` for rejected copy or landing pages, `manage_account_controls`
   for account limits.
5. Run `get_delivery_diagnosis` again to confirm nothing is left blocking.

New ads can take time in review; say so when that's the only thing left.

Make every change through the Adssassin tools, never by operating Ads Manager
(ads.openai.com) in the user's browser or with computer use. If a tool returns an error,
show the user the exact error and stop: don't apply the change some other way.
