---
name: launch-campaign
description: Plan and build a complete ChatGPT ads campaign (campaign, ad groups, context hints, ads and images) from the business's saved research, previewed and built paused. Use when someone wants to advertise a business, product or offer on ChatGPT, launch a new ChatGPT campaign, or reach people asking ChatGPT about what they sell.
---

# Launch a ChatGPT ads campaign

Work through the app's tools against the user's own ad account. Ask one question at a
time.

1. `connect_chatgpt_ads` to confirm the account. Stop and help them connect if needed.
2. `get_business_profile` for the site. If there's none, follow the get-started skill
   to research and save it first. Everything below uses the profile: its buyer
   segments, the questions they ask ChatGPT, proof, countries and brand guide.
3. Confirm the targeting: the profile's countries (or regions, found with
   `search_locations`) unless the user names others. Every campaign needs specific
   locations; the tools refuse "all locations". Platforms only if the user wants to
   limit them. If they have a customer list, excluding existing customers from a
   prospecting campaign is the usual use of custom audiences.
4. Ask for the budget, daily or lifetime, in the account currency. With no history, a
   common start is the clicks objective, a daily budget they're comfortable spending
   while it learns (often 30-100 a day), and maximize clicks; or a fixed bid near their
   Google Ads cost per click for the same offer. Choose the conversions objective only
   when a standard conversion event is active.
5. Plan one ad group per buyer segment or use case. For each, write 10-40 context
   hints from that segment's real conversation moments, in their words (at least 5).
6. Write 2-3 ad versions per ad group (the ad-copywriter skill), check them with
   `check_ad_copy`, and design the images (the ad-images skill): a designed graphic
   for every ad, not just a photo from the site.
7. `show_ad_preview` for each ad group, with its `ad_group` name and `context_hints`, so
   the user sees the cards in square and landscape placements and the conversations they
   target, and picks or edits.
8. `build_chatgpt_campaign` without confirm: it returns a preview of the whole campaign,
   built paused. Show it, get the user's approval, then call again with `confirm=true`.
9. `get_delivery_diagnosis` on the new campaign. When the user says go, launch it with
   `set_status` (preview first, then `confirm=true`).
10. Suggest checking back in a few days with the performance-review skill, and setting
    up conversion tracking if the profile's main action isn't tracked yet.

Keep targeting specific: the profile's countries unless the user names others, and no
ad group without context hints.

Make every change through the Adssassin tools, never by operating Ads Manager
(ads.openai.com) in the user's browser or with computer use. If a tool returns an error,
show the user the exact error and stop: don't apply the change some other way.
