# Update 1.0.9: names only

1.0.8 is approved and listed. 1.0.9 changes names and nothing else: same tools, MCP server, skills
instructions, icon, links, capabilities and review test cases.

| Field | 1.0.8 | 1.0.9 |
|---|---|---|
| `interface.displayName` | Google Ads Agent by Adssassin | **Google Ads by Adssassin AI** (26 characters) |
| `interface.shortDescription` | AI Audit & Fix Google Ads | **Manage & Analyze Google Ads** |
| `longDescription`, first sentence | "Google Ads Agent by Adssassin is an AI agent for Google Ads. It connects your Google Ads accounts so you can audit them, …" | "**Google Ads by Adssassin AI connects your Google Ads accounts to your AI assistant** so you can audit them, …" (the rest is unchanged) |
| Onboarding skill | `skills/get-started` | `skills/google-ads`, shown as **Google Ads** (same instructions) |

Skill display names, set in each skill's `agents/openai.yaml` (`interface.display_name`). The `name` in
`SKILL.md` stays lowercase with hyphens, as the skill format requires:

| Skill folder | Display name |
|---|---|
| `google-ads` (was `get-started`) | Google Ads |
| `google-ads-audit` | Google Ads Audit |
| `wasted-spend-sweep` | Wasted Spend Sweep |
| `build-search-campaign` | Build Search Campaign |
| `rsa-copywriter` | RSA Copywriter |

If the dashboard still lists the skills by their lowercase names after upload, the fallback is to put the
display name in `SKILL.md`'s `name` field as well, and check the automated findings for a name error.

## Build the ZIP

```
cd chatgpt-app/plugin-bundle && zip -r -X ../adssassin-plugin-submission-1.0.9.zip plugin.json mcp.json skills assets
```

## Steps

1. **Metadata & Skills → Create draft from ZIP** with `adssassin-plugin-submission-1.0.9.zip`. Check the findings.
2. Reviewer note:

> This version only renames the listing. The name changes from "Google Ads Agent by Adssassin" to "Google Ads by
> Adssassin AI", the subtitle to "Manage & Analyze Google Ads", and the description's first sentence to match.
> The skills get display names, and the onboarding skill's folder is renamed from get-started to google-ads with
> the same instructions. Tools, MCP server, icon, links and test cases are unchanged from 1.0.8.

## The MCP card (still "Adssassin AI for Google Ads", black "A")

The server's display title becomes **Google Ads by Adssassin AI** (adssassin-google-ads-mcp,
`SERVER_TITLE` in `src/server.ts`). Its icon is already the red mark, the same file as the listing logo.
Once that deploys:

1. MCPs tab → the card → **Rescan**.
2. If the name and icon don't change, **Reconnect**, then **Rescan** again.
3. If it still shows the old name and black "A", OpenAI stores the card on their side. Ask OpenAI support to
   refresh the MCP display name and icon from `serverInfo` for plugin
   `plugin_asdk_app_6aecdfa4c0148191b016199246fd6698`.
