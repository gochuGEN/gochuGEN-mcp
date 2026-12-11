# gochuGEN

Easily create ads, AI UGC, statics and copy for your company. Optimized for agents.

Paste your website once. We learn your brand to get you the best quality ads, media and copy.

- Website: https://gochugen.com
- MCP set-up page: https://gochugen.com/mcp
- API docs: https://app.gochugen.com/docs

## What it does

- **Set up your company.** Reads your website and your social accounts to learn your company, products and voice.
- **Track competitors.** Finds the ads and posts your competitors run.
- **Remix an ad.** Turns a competitor ad into your own, with your facts.
- **Make ads.** Static ads, AI UGC videos and copy in your brand.
- **Plan posts.** Puts your ads on your content calendar.

## The MCP server

gochuGEN is a hosted MCP server that lets Claude, ChatGPT, Cursor or any MCP client produce ads from start to finish.

```
https://app.gochugen.com/mcp
```

It uses Streamable HTTP. There is nothing to install.

## How to connect

### The short way

Send your agent this line:

```
set up gochuGEN — https://app.gochugen.com/llms.txt
```

Your agent adds the server to itself. A browser opens and you approve it.

### Claude Code

```
claude mcp add --transport http gochugen https://app.gochugen.com/mcp
```

### Cursor and other clients with an MCP file

```json
{"mcpServers": {"gochugen": {"url": "https://app.gochugen.com/mcp"}}}
```

### With a key

For a script or a server. Make a key in the app: Settings, Agents.

```
claude mcp add --transport http gochugen https://app.gochugen.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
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

### Things to ask

- Set up my company from mysite.com and make my first ads.
- What are my competitors running this week?
- Remix their best ad for our brand.
- Schedule the new ads for next week.

## Credits and plans

Your agent uses your credits, at the same prices as the app. On your free credits it can set up your company and make image ads. Competitors, the calendar and video need a plan. Plans start at $25 a month.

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
