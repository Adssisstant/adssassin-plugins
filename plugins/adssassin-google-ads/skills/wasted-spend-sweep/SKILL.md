---
name: wasted-spend-sweep
description: Find wasted Google Ads spend and mine negative keywords from the account's own search terms through Adssassin, then apply the negatives the user approves. Use when someone wants to cut wasted spend, clean up search terms, add negative keywords, or stop paying for irrelevant clicks. Requires the Adssassin MCP connected.
---

# Wasted-spend sweep through Adssassin

Work against the live account with the Adssassin MCP tools below.

1. **`list_accounts`** → confirm the `customer_id`.
2. Use the period the user names, or the last 30 days.
3. **`analyze_wasted_spend`**: search terms that spend without converting, with
   proposed negatives. It works for every campaign type; for Performance Max it
   reads search-category insights. An empty result explains itself.
4. **`get_negatives_snapshot`**: the negatives already in place (campaign, ad
   group and shared lists), so you only propose real gaps.
5. Report the wasted spend in the period, the search terms behind it, and the
   monthly saving the negatives would bring.
6. Propose the negatives, grouped, with match types and the level (campaign, ad
   group, account or shared list). Leave out brand terms and anything that could
   convert. Show them with **`review_negative_keywords`**: in apps that show
   cards, the user unticks any to keep and approves the rest there. Nothing is
   applied yet.
7. Add only the negatives the user approves with **`add_negative_keywords_bulk`**.
   It previews by default; after explicit approval, call it again with
   **`confirm=true`**. Report what was added.
8. If a tool reports a plan limit (`FREE_CHANGES_EXHAUSTED`,
   `OPERATIONS_EXHAUSTED`, `FEATURE_NOT_IN_PLAN`, `EXECUTION_NOT_IN_PLAN`), tell
   the user plainly what the limit is and stop.

Only mine negatives from the account's own search-term data, and never invent terms.
