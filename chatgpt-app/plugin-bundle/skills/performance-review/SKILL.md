---
name: Performance Review
description: Review how a Google Ads account performed this week or month against the period before, explain what changed and why, and list the next actions. Use when someone asks how their Google Ads did, why cost per conversion, CPA, ROAS, spend or conversions went up or down, wants a weekly or monthly check-in, or asks what to look at this week. Requires the Adssassin MCP connected.
---

# Google Ads performance review, via Adssassin

Work entirely through the **Adssassin MCP** against the live account. This
review only reads the account; nothing changes unless the user approves a
change at the end.

1. **`list_accounts`** to confirm the `customer_id`. If the user manages
   several accounts and hasn't named one, ask which.
2. Pick the window. Default to the last 7 days against the 7 days before;
   use the last 30 days against the 30 before when the user says "month".
3. **`compare_periods`** for both periods in one call. It returns the
   account and each campaign (spend, clicks, conversions, CPA and ROAS, with
   the change), plus impression share lost to budget and to rank. The
   campaigns with the biggest changes are what moved the total.
4. Find why. Use only the checks that fit the change:
   - **`get_change_history`**: budget, bid, status or ad changes made in the
     window, which are often the cause.
   - **`get_search_terms`**: new search terms spending without converting.
   - **`get_impression_share`**: absolute-top share and more detail when
     lost impression share in step 3 moved.
   - **`get_conversion_breakdown`**: whether a conversion action stopped or
     started counting, before blaming the campaigns.
5. Report in this order:
   - **The headline**: one sentence on what changed, in numbers.
   - **Why**: the two or three causes the data supports, each with its
     figures.
   - **Next actions**: up to five, most valuable first, each naming the
     campaign, keyword or setting it applies to.
   - **Worth checking next week**: one or two things to look at again, such
     as a budget change that needs a week of data.
6. Evidence rules:
   - Treat changes on fewer than about 10 conversions as noise, and say so.
   - Don't judge a campaign in its first two weeks or after a bidding
     strategy change while it is still learning.
   - If conversions dropped to zero while spend continued, check tracking
     first (step 4, conversion breakdown) and report that before anything
     else.
7. If the user wants to act on a recommendation, use the matching tool
   without `confirm` first to show the preview, and apply with
   `confirm=true` only after the user approves.

Never invent numbers; every figure comes from a tool result.
