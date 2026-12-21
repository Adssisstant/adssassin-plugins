---
name: google-ads-audit
description: Run a measurement-first Google Ads account audit through Adssassin: wasted spend, conversion tracking, account structure, Quality Score, and a prioritized fix list. Use when someone wants to audit, review, diagnose, or "look at" a Google Ads account, asks why an account is underperforming, or wants to find wasted budget. Requires the Adssassin MCP connected.
---

# Google Ads audit through Adssassin

Audit the live account with the Adssassin MCP tools below. Base every finding on
the account's own data, not on general assumptions. Nothing is changed during an
audit.

1. **`list_accounts`** to find the `customer_id` (and `login_customer_id` for an
   account under a manager account). If more than one account is visible, ask
   which one.
2. Use the period the user names, or the last 30 days.
3. Gather the evidence, in this order:
   - **`get_account_overview`**: the baseline. Spend, conversions, cost per
     conversion and the trend.
   - **`get_conversion_breakdown`**: what the conversions actually are. Check this
     before trusting any CPA or ROAS. If page views or duplicates count as
     conversions, every number after them is wrong.
   - **`get_impression_share`**: whether campaigns are held back by budget or by
     ad rank.
   - **`discover_opportunities`**: a scan for wasted spend, quality issues and
     budget limits.
   - **`analyze_wasted_spend`**: search terms that spend without converting, and
     negative-keyword candidates.
   - **`get_performance_breakdown`** by device, and **`get_geo_performance`**:
     segments that drag results down.
   - **`get_change_history`** for the last 30 days: what changed, to line up
     against any shift in results.

   For a full sectioned report, **`run_audit_phase`** runs phases 1 (money and
   structure), 2 (efficiency: Quality Score, wasted spend, ad copy, extensions)
   and 3 (measurement), in that order. **`search_expert_knowledge`** looks up
   best practice when the data raises a strategy question.
4. Present findings **prioritized by impact**. Give each one the evidence (the
   tools' numbers), the concrete fix, and what it would change. Lead with
   measurement problems and wasted spend: they move the most money. Say so when a
   point is your own judgment rather than the data.
5. **`show_audit_summary`** with those findings shows them as a prioritized
   scorecard.
6. If the user wants a fix made, the tool that makes it returns a preview by
   default. Show the exact before and after, get explicit approval, then call the
   same tool again with **`confirm=true`**.
7. If a tool reports a plan limit (`FREE_CHANGES_EXHAUSTED`,
   `OPERATIONS_EXHAUSTED`, `FEATURE_NOT_IN_PLAN`, `EXECUTION_NOT_IN_PLAN`), tell
   the user plainly what the limit is and stop. Don't try to work around it.

Be concrete and brief. A finding the user can't act on is noise.
