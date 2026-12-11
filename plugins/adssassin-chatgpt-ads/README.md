# ChatGPT Ads by Adssassin: Claude plugin

Bundles the **Adssassin ChatGPT Ads MCP** (`https://chatgpt.adssassin.ai/claude/mcp`) and the
skills that drive it, so one install gives Claude the connection **and** the
workflows for running ads in ChatGPT conversations through your own ChatGPT (OpenAI)
ad account. Every change is shown as a preview first and only applied after you
approve it. Made by Adssassin; not affiliated with or endorsed by OpenAI.

## What's inside
- `.claude-plugin/plugin.json`: the plugin manifest.
- `.mcp.json`: the ChatGPT Ads MCP server (remote, Streamable HTTP, OAuth).
- `skills/`:
  - `get-started`: connect the ad account and save the business profile.
  - `launch-campaign`: plan and build a full campaign.
  - `ad-copywriter`: chat-card ad copy and context hints.
  - `ad-images`: on-brand ad images (Claude designs them as SVG and the server renders them).
  - `performance-review`: results against the previous period, and what to change.
  - `fix-delivery`: why ads aren't showing, and the fixes.
  - `conversion-tracking`: pixel, Conversions API and conversion events.

## Install (Claude Code)
```
/plugin marketplace add Adssisstant/adssassin-plugins
/plugin install adssassin-chatgpt-ads@adssassin
```
On first use the MCP asks you to sign in to Adssassin (run `/mcp` if it doesn't).
Then ask "Is my ChatGPT ad account connected?" and follow the link to connect your
ad account with an Advertiser API key from ChatGPT Ads Manager (Settings). The key
goes on Adssassin's own page, never in the chat, and is stored encrypted.

In Claude (web, desktop, mobile) without the plugin, add
`https://chatgpt.adssassin.ai/claude/mcp` as a custom connector (Settings, Connectors).
That's the Claude endpoint: the same tools as ChatGPT's `/mcp`, without AI image
generation, which Claude's connector directory doesn't accept.

## Validate before publishing
```
claude plugin validate ./plugins/adssassin-chatgpt-ads
claude plugin validate ./
```

The skills follow the ChatGPT version (adssassin-google-ads-mcp repo,
`openai-plugin/skills`), with two differences: images are designed and rendered with
`render_ad_graphic` (the Claude endpoint has no `generate_ad_image`), and the copy,
context-hint, targeting and image rules are written into the skills instead of read
from `get_chatgpt_ads_playbook`, so what each skill does is fixed in the plugin itself.
Keep the two in step.

Privacy: https://chatgpt.adssassin.ai/privacy · Support: support@adssassin.ai
