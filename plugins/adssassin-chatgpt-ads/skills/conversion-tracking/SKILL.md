---
name: conversion-tracking
description: Set up conversion tracking for ChatGPT ads (the pixel or Conversions API, the conversion events, and the campaigns that optimize for them) and check that events arrive. Use when someone wants to track sales, leads or signups from ChatGPT ads, asks whether tracking works, or needs a pixel or the Conversions API.
---

# Conversion tracking for ChatGPT ads

1. `list_conversion_setup` to see what exists: data sources (pixels), conversion events,
   and whether test events are arriving.
2. Ask which action counts as success, using the business profile's main action (buy,
   book, sign up, call) as the default.
3. No data source yet: `create_conversion_source`. For a website, it returns how to add
   the pixel, for the user's developer or site builder. For server-side events, it can
   set up the Conversions API; the secret never appears in the chat, and the confirmed
   result gives a one-time page where the user sees it.
4. `create_conversion_event` for each action to count (a purchase, a lead, a signup),
   from that data source.
5. Point the campaigns at the event with `update_chatgpt_campaign` so they optimize for it.
6. Once the pixel is on the site, run `list_conversion_setup` again to confirm events
   arrive, and `get_conversion_report` once there is traffic.

Every step that creates or changes something shows a preview first and applies with
`confirm=true` after the user approves.

Make every change through the Adssassin tools, never by operating Ads Manager in the
user's browser. If a tool returns an error, show the user the exact error and stop:
don't apply the change some other way.
