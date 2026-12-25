# gochuGEN MCP Server — AI Ad Generator (Static Ads, AI UGC Video & Competitor Remixes)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gochugen-gochugen-mcp-53479ef7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gochugen-gochugen-mcp-53479ef7)

Official hosted remote **Model Context Protocol (MCP)** server for [gochuGEN](https://www.gochugen.com/) (`com.gochugen/gochugen`). Connect **Claude, ChatGPT, Cursor, Windsurf, or any MCP client** to turn a website URL into a brand profile, research and remix competitor ads, generate static image ads and 15-second AI UGC videos with sound, write channel copy, and schedule posts — all with **41 hosted tools** and zero local install.

- **MCP Endpoint (Streamable HTTP, OAuth 2.1):** `https://app.gochugen.com/mcp`
- **Official MCP Registry:** `com.gochugen/gochugen`
- **Website:** https://www.gochugen.com/
- **MCP Setup & Full Guide:** https://www.gochugen.com/mcp
- **Agent Docs (`llms.txt`):** https://app.gochugen.com/llms.txt
- **API Reference:** https://app.gochugen.com/docs

## What It Does

- **Brand onboarding from a URL:** Reads your website and social accounts to build your company profile, ICP, and style guide.
- **Static ads & campaign series:** Generates on-brand static ads (`static_auto`, `static_manual`) or 2–10 matching A/B ad sets (`create_campaign_series`) using 2,000+ proven ad formats.
- **AI UGC videos:** Generates 4–15s creator-style UGC video ads with sound (720p, Seedance 2.0) and scripts without filming.
- **Competitor ad research & remix:** Tracks active competitor ads/posts and remixes winning formats for your brand (`read_ad`, `remix_picture`, `remix_video`).
- **Copy, hooks & scheduling:** Writes X, LinkedIn, Meta, and search copy, accesses 130+ viral hooks, schedules on a content calendar, and publishes to X.

## How to Connect

### Fastest (Any MCP Agent)

Paste this line in your agent's chat — it reads `/llms.txt`, configures the server, and opens browser OAuth approval:

```text
set up gochuGEN — https://app.gochugen.com/llms.txt
```

### Claude Code

```bash
claude mcp add --transport http gochugen https://app.gochugen.com/mcp
```

Then run `/mcp` inside Claude Code and approve in the browser.

### Claude.ai, Claude Desktop & ChatGPT

Add a custom remote MCP connector using:

```text
https://app.gochugen.com/mcp
```

Sign in once via browser OAuth 2.1 — no API key needed.

### Cursor & MCP Config Files (`mcp.json`)

```json
{
  "mcpServers": {
    "gochugen": {
      "url": "https://app.gochugen.com/mcp"
    }
  }
}
```

### Scripts, CI, or Clients Without OAuth (API Key)

Create a revocable personal key in **Settings → Agents** inside [app.gochugen.com](https://app.gochugen.com):

```bash
claude mcp add --transport http gochugen https://app.gochugen.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "mcpServers": {
    "gochugen": {
      "url": "https://app.gochugen.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Example Prompts

- *"Set up my company from mysite.com and make 3 static ads."*
- *"What ads are my top competitors running this week?"*
- *"Remix their best-performing static ad for our brand."*
- *"Write a 15-second UGC video script and generate the video ad."*
- *"Schedule the new ads for Monday, Wednesday, and Friday."*

## Pricing & Free Starter Credits

Your agent spends the same credits as the web app. New accounts include **10,000 free starter credits (~10 static ads)** to test onboarding and static ad generation; competitor tracking, calendar scheduling, and video require a paid plan.

| Plan | Price | Monthly Credits | Approx. Output | Brands & Competitors |
| --- | --- | --- | --- | --- |
| **Free credits** | $0 | 10,000 once | ~10 static ads | 1 company |
| **Solo** | $25/mo | 88,000 | ~122 static ads (~$0.20 ea) or ~7× 15s videos ($3.24 ea) | 1 company, 3 competitors |
| **Studio** | $79/mo | 275,000 | ~382 static ads or ~24× 15s videos | 2 companies, 6 competitors |
| **Pro** | $199/mo | 700,000 | ~972 static ads or ~61× 15s videos | 5 companies, 10 competitors |

Full comparison & pricing breakdown: https://www.gochugen.com/pricing · https://www.gochugen.com/compare

## Tools

41 tools. A tool that starts work answers a `job_id`. Call `get_job` until the job is done.

### Account and companies

| Tool | What it does |
| --- | --- |
| `get_account` | The plan, the credits left this month, and the limits of the plan. |
| `list_companies` | Every company the account owns. |
| `create_company` | Reads the company's website and social accounts and writes the brand profile. |

### Jobs

| Tool | What it does |
| --- | --- |
| `get_job` | The status of a job and its result. |
| `cancel_job` | Stops a job that is queued or running. |
| `list_jobs` | The jobs of the account's companies, newest first. |

### Brand

| Tool | What it does |
| --- | --- |
| `get_profile` | What the company does, who buys and why, and the facts an ad may repeat. |
| `edit_profile_file` | Saves one profile file: the company, the ideal customer profile or the style guide. |
| `set_icp` | Sets the list of ideal customer profiles. |
| `set_handles` | Sets the company's social accounts and its category. |
| `list_kit` | The logo and the product photos the ads use. |
| `get_kit_file` | One file from the brand kit. |
| `add_kit` | Adds a logo or a product photo. |
| `delete_kit` | Removes a file from the brand kit. |

### Make ads

| Tool | What it does |
| --- | --- |
| `list_references` | Proven ads a static ad can be modelled on. |
| `get_reference_picture` | A small picture of one reference ad. |
| `static_auto` | Makes a static ad. The reference ad is picked and the headline is written for you. |
| `static_manual` | Makes a static ad from the parts you pick: the reference ad, the headline, the small text. |
| `create_campaign_series` | Makes 2 to 10 static ads in one look for a campaign or an A/B test. |
| `make_picture` | A picture from words, or an edit of a picture. |
| `make_video` | A video from a prompt or a script. Needs a plan. |
| `write_script` | A script for a video, or any short text. |
| `list_library` | Every picture, video and brand kit asset in the company's Library. |
| `get_file` | The picture, video or text a job made. |

### Write content

| Tool | What it does |
| --- | --- |
| `write_content` | Writes copy in the types you ask for, with several versions of each. Needs a plan. |

### Competitors

| Tool | What it does |
| --- | --- |
| `find_competitors` | Finds competitors with a web search and saves them as suggestions. Needs a plan. |
| `set_competitors` | Sets the list of competitors to track. Needs a plan. |
| `scan_competitors` | Reads the ads and the posts of every competitor on the list. Needs a plan. |
| `list_competitor_ads` | The competitors' ads and social posts. Needs a plan. |
| `get_competitor_picture` | The picture of a competitor ad or post. Needs a plan. |

### Hooks

| Tool | What it does |
| --- | --- |
| `list_hooks` | Social and X post hooks, with scores for what is trending. |
| `list_static_patterns` | Headline and layout formulas for static ads. |
| `manage_hook` | Stars, uses, adds or deletes a hook in the brand's hook library. |

### Remix

| Tool | What it does |
| --- | --- |
| `read_ad` | Reads a competitor ad or your own ad and writes a remix recipe. Needs a plan. |
| `remix_picture` | Your version of a picture ad that was read. |
| `remix_video` | Your version of a video ad that was read. Needs a plan. |

### Analytics

| Tool | What it does |
| --- | --- |
| `get_analytics` | Views, likes and engagement of your posts, and the posts that beat your median. |
| `track_post` | Adds a live X post to Analytics. |

### Calendar and publishing

| Tool | What it does |
| --- | --- |
| `get_calendar` | Every planned day and its posts. |
| `set_calendar` | Adds, moves, edits or removes posts on the calendar. |
| `publish_post` | Publishes text, a picture or a video to the company's X account. Needs a plan. |
