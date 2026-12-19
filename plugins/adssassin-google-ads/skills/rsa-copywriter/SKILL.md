---
name: rsa-copywriter
description: Write high-converting Google responsive search ads (headlines and descriptions) for a business through Adssassin, grounded in its real offerings, then add them to an ad group on approval. Use when someone wants Google Ads copy, RSAs, headlines, or descriptions, or gives a business URL and asks for search ads. Requires the Adssassin MCP connected.
---

# RSA copywriter through Adssassin

Ground the copy in the real business and the live account, through the Adssassin
MCP tools below, not generic templates.

1. **`research_brand`** on the business URL: offerings, pricing, proof points and
   positioning.
2. If the account already runs ads, read what's there: **`get_ads`** for the ad
   group's current headlines, ad strength and pinning, and **`get_search_terms`**
   for the words searchers actually use.
3. Draft the RSA within Google's limits: up to 15 headlines (30 characters or
   fewer) and 4 descriptions (90 characters or fewer). Count every character,
   spaces included.
   - Cover distinct angles: the offer, the main benefit, proof (a number, reviews,
     years in business), the searcher's own words, and a clear call to action.
   - Put the main keyword in several headlines.
   - Pin only when something must always show, such as a required disclaimer.
   - Avoid generic filler, and never make trademark or superlative claims the
     business can't back up.
4. Show the full ad for review, with each line's character count.
5. To add it, use **`create_responsive_search_ad`** on the chosen ad group. It
   previews by default and creates the ad paused; after explicit approval, call it
   again with **`confirm=true`**.
6. If a tool reports a plan limit, tell the user plainly what the limit is and
   stop.
