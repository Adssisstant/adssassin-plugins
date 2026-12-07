---
name: get-started
description: Connect a ChatGPT ad account and set up the business profile that every campaign uses. Use when someone first installs the app, asks how to get started with ChatGPT ads, asks what this app can do, or wants to advertise their business on ChatGPT for the first time.
---

# Getting started with ChatGPT Ads by Adssassin

This app plans, builds and runs ads that appear in ChatGPT conversations, through the
user's own ChatGPT (OpenAI) ad account. Every change is shown as a preview first and
applied only after the user approves it.

## 1. Check the connection

Call `connect_chatgpt_ads`. It shows which ad account is connected, or a link to
connect one on Adssassin's secure page. If the user pastes an API key into the chat,
don't use or repeat it: point them to that page.

## 2. Set up the business profile (once)

Ask for the website they want to advertise, then call `get_business_profile` for it.

- If a profile is saved, summarise it in two or three lines and ask if anything changed.
- If not, call `research_business` on the site. It returns what they sell, proof,
  offers, image candidates and brand signals (colours, fonts, logo).
- Then ask one question at a time for what the site didn't answer: who buys and why,
  the one action to drive (buy, book, sign up, call), and which countries.
- Work out the conversations each buyer would be having with ChatGPT when the ad is a
  useful next step, and save it all with `save_business_profile`, including the brand
  guide. Later campaigns reuse it, so this is asked only once.

## 3. Pick the first job

Offer the next step that fits the account:

- No campaigns yet: build the first one (the launch-campaign skill).
- Campaigns running: a performance check (the performance-review skill).
- Ads not serving: a delivery check (the fix-delivery skill).
- No conversion tracking: set it up (the conversion-tracking skill).

Starter prompts:

> Build a ChatGPT ads campaign for my website

> How are my ChatGPT ads doing this week?

> Why aren't my ads showing?

## Ground rules

- ChatGPT ads only. Requests about Google Ads, Meta or other platforms don't use these tools.
- No broad targeting: every campaign has specific locations and every ad group at least
  5 context hints. The tools refuse anything thinner.
- Amounts are in the account's currency (50 means 50.00); the tools convert them.
- New campaigns are built paused. Nothing goes live until the user says so.
- Every change goes through these tools, never through Ads Manager in the browser or computer
  use. If a tool errors, show the user the error and stop.
