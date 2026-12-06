# Claude directory submission: ChatGPT Ads by Adssassin

Two submissions, both in the developer portal at https://claude.ai/directory/manage
(Submit new). Anthropic asks for both when a plugin points at your own server:

1. **MCP connector**: the server `https://chatgpt.adssassin.ai/claude/mcp`.
2. **Plugin bundle**: `plugins/adssassin-chatgpt-ads` in this repo.

Submit from a paid Claude plan. On Team or Enterprise, an Owner submits.
Requirements were checked against claude.com/docs/connectors and the Anthropic
Software Directory Policy on 6 December 2026.

## Why a separate Claude endpoint

`/claude/mcp` serves the same tools and sign-in as ChatGPT's `/mcp`, with two
differences:

- **No `generate_ad_image`.** The directory doesn't accept connectors that
  generate images with AI models. Design tools are allowed, so `render_ad_graphic`
  stays: Claude designs the ad as SVG and the server renders it. That's how images
  already worked in Claude.
- **`destructiveHint: true` on every tool that changes anything.** The directory
  reads it as "modifies or deletes data". ChatGPT's `/mcp` keeps OpenAI's meaning
  (deletions only).

## Before you submit (blockers)

1. **Test every tool in Claude yourself.** The portal makes you confirm it.
   Add `https://chatgpt.adssassin.ai/claude/mcp` as a custom connector (Settings,
   Connectors), sign in, and run each tool from a conversation. The demo reviewer
   login works for this.
2. **Screenshots.** The cards are MCP Apps, so the listing needs 3-5 PNG
   screenshots from Claude, each at least 1000px wide, cropped to the card, each
   with the prompt that produced it (see below). Video and GIF aren't accepted.
3. **OpenAI's OK on API keys.** Same open question as the ChatGPT submission. The
   data handling step asks whose API this is (see step 7).
4. **Contact email** for the Company and Compliance steps.

## 1. Connection

| Field | Value |
|---|---|
| Server URL | `https://chatgpt.adssassin.ai/claude/mcp` |
| URL type | Single URL |

## 2. Tools

The tools sync from the server (39). Every tool has a `title` and a `readOnlyHint`
or `destructiveHint`; `claudeEndpoint.test.ts` in adssassin-google-ads-mcp
checks it.

## 3. Listing

| Field | Value |
|---|---|
| Server name (max 100) | ChatGPT Ads by Adssassin |
| URL slug (permanent) | `adssassin-chatgpt-ads` |
| Categories (1-5) | Marketing, plus Business or Productivity if offered. Pick from the portal's list |
| Documentation URL | https://github.com/Adssisstant/adssassin-plugins/tree/main/plugins/adssassin-chatgpt-ads |
| Privacy policy URL | https://chatgpt.adssassin.ai/privacy |
| Support contact | support@adssassin.ai |
| Icon | `plugins/adssassin-chatgpt-ads/.claude-plugin/icon.png` (1024 x 1024 PNG) |

**One-liner (max 200):**
> Plan, build and run ads in ChatGPT conversations through your own ChatGPT ad account, with every change previewed for your approval.

**Description (max 2,000):**
> Advertise on ChatGPT from Claude. Connect your own ChatGPT (OpenAI) ad account, then plan, build and run campaigns that reach people while they ask ChatGPT for help.
>
> Research once, reuse it: Claude reads your website and saves a business profile with your customers, the questions they bring to ChatGPT, your proof and your brand guide (colours, fonts, logo, tone). Every campaign after that starts from it.
>
> Write ads that fit the conversation: chat-card ads (title, body and context hints) in your brand's voice, checked against ChatGPT's display limits and previewed as cards before anything is created.
>
> On-brand images: use your own product photos, or have Claude design a graphic with your logo and colours. Each image is designed square, with the landscape version built around it.
>
> Build campaigns in one step, with specific locations and context hints written from your customers' conversations. Campaigns start paused unless you ask to launch.
>
> Know what's working: spend, clicks, CTR, conversions and ROAS against the previous period; why an ad isn't showing and how to fix it; change history; conversion tracking with the pixel or Conversions API; custom audiences and product feeds.
>
> You stay in control: every change is shown as a preview first and only applied after you approve it. Your Advertiser API key is entered on Adssassin's own page, never in the chat, and stored encrypted.
>
> Made by Adssassin (Renew Enterprises LLC). Not affiliated with or endorsed by OpenAI.

## 4. Use cases

**Primary use cases:**
- Build a ChatGPT ads campaign for a website, from research to a paused campaign ready to launch.
- Report on ChatGPT ads performance and recommend changes.
- Find out why ads aren't delivering and fix it.
- Write and test new ad copy and images.
- Set up conversion tracking.

**What users need before connecting:** a ChatGPT (OpenAI) ad account and an
Advertiser API key from ChatGPT Ads Manager (Settings). Signing in creates an
Adssassin account.

**Reads or writes:** both. Writes always preview first and apply only after the
user approves.

**Example prompts** (the policy asks for at least 3 that work on the test account):
1. Is my ChatGPT ad account connected?
2. How did my campaigns do in the last 30 days?
3. Why isn't my winter jackets campaign running?
4. Add the hint "best socks for trail running in the rain" to the wet and rocky trails ad group.
5. Design a square ad graphic for the trail running shoes campaign with our logo and the headline "Grip wet rock".

## 5. Company

| Field | Value |
|---|---|
| Company | Renew Enterprises LLC (Adssassin AI) |
| Website | https://adssassin.ai |
| Primary contact | **you fill in** |

## 6. Authentication

- Sign-in required: yes (OAuth).
- Method: OAuth 2.0 through Clerk with dynamic client registration and PKCE
  S256. No client ID or secret to give Anthropic.
- Claude's callback (`https://claude.ai/api/mcp/auth_callback`) and Claude Code's
  loopback callbacks are registered by DCR, so there's nothing to allowlist.

## 7. Data handling

- **Whose API:** the server calls OpenAI's Advertiser API with each advertiser's
  own key. Pick "a third party's API you don't control" unless OpenAI has
  confirmed in writing; then pick "proxied from a partner with permission".
- **Personal health data:** no.
- **Sponsored content:** no. The connector doesn't show ads or sponsored content
  in Claude. It's a tool for advertisers to manage their own campaigns on another
  platform. If the portal has a notes field, say that.

## 8. Test & launch

Confirm you ran every tool (blocker 1). Don't put credentials in the portal. If
the listing goes to Verified review, a reviewer emails for test access: reply with
the demo reviewer login. Its account is the fictional "Northpeak Trail Co. (demo)",
where nothing spends and nothing reaches OpenAI.

## 9. Compliance (7 acknowledgements)

- Directory guidelines, prompt injection, public documentation: yes.
- First-party API usage: see step 7.
- Financial transactions: the connector moves no money. Budget changes are
  settings on the advertiser's account, previewed and approved first.
- AI media generation: none on `/claude/mcp`. `render_ad_graphic` renders an SVG
  that Claude designs; no AI model makes the image.
- Conversation data: tools receive only their arguments. No chat history,
  memory or files are read, and analytics hold metadata only (tool name, outcome,
  timing).

## 10. Screenshots (MCP Apps carousel)

3-5 PNG files, at least 1000px wide, cropped to the card, taken in Claude on the
demo account:

| Card | Prompt |
|---|---|
| Connect card | Is my ChatGPT ad account connected? |
| Performance report | How did my campaigns do in the last 30 days? |
| Ad preview (square and landscape) | Show me the trail running shoes ads as they'd look in a chat |
| Change preview with Approve | Pause the trail running shoes campaign |
| Delivery diagnosis | Why isn't my winter jackets campaign running? |

**Allowed link URIs:** `https://chatgpt.adssassin.ai` and `https://adssassin.ai`
(the connect page and the website).

---

## Plugin bundle

| Step | Value |
|---|---|
| Source | GitHub `Adssisstant/adssassin-plugins`, path `plugins/adssassin-chatgpt-ads`, branch `main` (the repo must be public to publish) |
| Validate | Passes `claude plugin validate ./plugins/adssassin-chatgpt-ads` |
| Listing | Read from `plugin.json` and the plugin README |
| Data handling | As in step 7 above |
| Compliance | Contact email (you fill in) and 4 acknowledgements |

Pair it with the connector listing once both are in. Bump `version` in
`plugin.json` with every change you resubmit.

## Risks to know about

- **"Advertising vehicle" rule.** The policy excludes software that "serves
  advertisements, sponsored content, paid product placements, or exists primarily
  as an advertising or promotional vehicle". This app serves no ads in Claude; it
  manages the advertiser's own campaigns on ChatGPT. Ad platform connectors are
  already in the directory, so this reading should hold, but a reviewer could ask.
- **The name.** "ChatGPT" is OpenAI's trademark. The policy's only trademark
  rule is no IP infringement, and the name says "by Adssassin" with a
  not-affiliated line, but a reviewer could still raise it.
- **Third-party API.** Without OpenAI's written OK, step 7 is "a third party's
  API", which may send the listing to closer review.
