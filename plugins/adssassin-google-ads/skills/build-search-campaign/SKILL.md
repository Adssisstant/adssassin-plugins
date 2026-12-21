---
name: build-search-campaign
description: Build a new Google Ads Search campaign end-to-end through Adssassin: research the business, pick keywords, structure ad groups, write ads, set budget and bidding, all created paused for approval. Use when someone wants to launch, create, or set up a new Google Ads search campaign, or build out a new offer. Requires the Adssassin MCP connected.
---

# Build a Search campaign through Adssassin

Build everything with the Adssassin MCP tools below. New campaigns and ads are
created **paused** so the user reviews them before anything spends.

1. **`list_accounts`** → confirm the `customer_id`.
2. Confirm with the user before building: the destination URL, the locations, the
   daily budget, and the action that counts as a conversion. Those are the easy
   things to get wrong.
3. Research first:
   - **`research_brand`** on the landing page: offerings, pricing, proof and
     positioning.
   - **`get_keyword_ideas`** from the main products or services: search volume,
     competition and bid estimates.
   - **`get_conversion_actions`**: check the account tracks the conversion the
     campaign should drive. If it doesn't, say so before building, because smart
     bidding needs it.
4. Propose the structure as a plan the user can edit: campaign settings, ad groups
   by theme, keywords with match types, a responsive search ad per ad group (the
   rsa-copywriter skill writes the copy), budget, bidding and starting negatives.
   **`search_expert_knowledge`** looks up best practice for a bidding or
   structure question.
5. Build with **`create_campaign`**. It previews the exact campaign by default;
   show it, get explicit approval, then call it again with **`confirm=true`**. It
   stays PAUSED unless the user asks to launch it live.
6. If a tool reports a plan limit, tell the user plainly what the limit is and
   stop; don't try to work around it.
