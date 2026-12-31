# AI Visibility Tracker & GEO Audit inside Claude

## Watch it run

https://github.com/user-attachments/assets/721c7b38-a9a6-47e3-9692-96f1b73455e0

**[ChatGPT SEO: Does AI Recommend Your Business? ($1 Check)](https://youtu.be/pOfccsgWg7Q)**: 6 minutes, also on YouTube.

One recorded check from start to finish: ask ChatGPT, Claude, Gemini and Perplexity two customer questions about deep dish pizza in Chicago, see which places they name, trace the 27 web pages they link to, and get the fixes for one page. The checks were recorded on December 30, 2026 in Claude on the web, with this plugin and its MCP connector added. They cost about USD 1.00 at Apify's free-plan prices. The four AIs were asked through their developer models with live web search, not through the consumer apps.

See how your brand shows up in AI answers without leaving Claude. Give it a brand and a category, and the plugin tells you whether **ChatGPT, Gemini, Perplexity and Claude** mention you, where you rank against competitors, which sources they cite instead of you, what ChatGPT, Gemini and Google AI Mode actually answer, which Google searches show an AI Overview, and what to fix on your pages so the engines can cite them. This is generative engine optimization (GEO, also called AEO) with real engine answers, not estimates.

It works in Claude chat, in Cowork and in Claude Code, and the same repository also installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). You need no accounts with the AI engines; the model usage is included in each check's price. Checks run as pay-per-event Apify Actors on your own Apify account, and you only pay for checks that complete.

**The author of this plugin is paid when you use it.** The plugin is free, but every check or audit runs a paid Actor (a hosted tool) that this plugin's author publishes on Apify Store. The author is FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`. The author is paid for every run, and each run is billed to your own Apify account at the prices under [Pricing](#pricing).

## What you can ask

- "Does ChatGPT mention Notion when people ask about note-taking apps?"
- "Run an AI visibility report for HubSpot in small-business CRM against Salesforce, Pipedrive and Zoho."
- "Which sites do Perplexity and Gemini cite for 'best project management software'? Are we one of them?"
- "Audit acme.com for AI search. Is ClaudeBot blocked? Do we have llms.txt?"
- "Why doesn't ChatGPT cite our pricing page? What should we change?"
- "Which of these 20 searches trigger a Google AI Overview, and who does it cite?"
- "Show me what ChatGPT, Gemini and Google AI Mode answer for 'best CRM for a small business' in Germany."
- "Is our Shopify store ready for AI shopping agents? Check UCP, ACP and product schema."
- "Where are people on Reddit asking for a tool like ours this month?"
- "What would a weekly AI visibility report cost for 10 prompts on four engines?"

Claude builds a realistic prompt set in your buyers' words, shows it with the cost, runs the checks, waits for the results and gives you tables with every prompt and engine accounted for. Checks that fail are listed as failed, never guessed.

## What is covered

| Question | Actor used | Per run | What you get |
|---|---|---|---|
| Do the engines name my brand in my category? | AI Visibility Tracker, one prompt | 1 prompt × 4 engines | per engine: mentioned or not, the sentence that mentioned you, competitors named |
| How do I rank per prompt and engine versus competitors? | AI Visibility Tracker, mention-only | up to 200 prompts × 4 engines | mentioned, position, share of voice, run-over-run gained, lost, improved, declined |
| Which sources do the engines cite, and is my site among them? | AI Visibility Tracker with citation extraction | up to 200 prompts × 4 engines | cited URLs and domains per answer, your citation rate, citation leaderboard, citation gap, sources gained and lost, 0 to 100 GEO score with prioritized fixes |
| What do the assistants actually answer? | AI Answers Scraper | up to 50 answers | the raw answer from ChatGPT, Gemini and Google AI Mode with cited sources, by country |
| Is this page written so AI can answer from it? | GEO Content Auditor | up to 50 pages | 0 to 100 answerability score, five sub-scores, issues, quick wins, missing schema, suggested FAQ |
| Can AI crawlers reach and read my site? | AI SEO Audit (`ai-readiness-auditor`) | up to 100 pages | robots rules for GPTBot, ChatGPT-User, Google-Extended, ClaudeBot and PerplexityBot, llms.txt, sitemap, Markdown for agents, JSON-LD, metadata, coded findings |
| Can AI shopping agents read and buy from my store? | Agentic Commerce Readiness Audit | up to 20 stores | 100-point score across UCP, ACP, product schema, trust and technical access, 37 checks, top fixes |
| Which Google searches show an AI Overview, citing whom? | Google AI Overview Checker | 25 queries | overview text, bullets, sections, cited sources with domains |
| Where do buyers ask for recommendations? | Reddit Buyer Intent & Brand Monitor | up to 500 posts | posts with a 0 to 100 buyer-intent score, matched phrases and brands |

Engines scored for mentions, rank and citations: Perplexity, ChatGPT, Claude and Gemini, each through a fixed model with live web search. Raw answers are also available from ChatGPT, Gemini and Google AI Mode as a signed-out visitor sees them. Not covered: Bing Copilot, Grok, paid-tier models, personalized answers, and historical data before your first run.

Two earlier Actors, AI Citation Monitor and AI Brand Reach Checker, were retired on 2026-12-06 and their features moved into the AI Visibility Tracker. This plugin no longer calls them; history recorded with them does not carry over, so the first run after updating starts a new baseline.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install ai-visibility-geo-audit --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install ai-visibility-geo-audit@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=ai-visibility-geo-audit). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **ai-visibility** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to the seven Actors above. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try a brand check without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask Claude about your brand.

In Claude Code, connect the server with `/mcp`: choose **ai-visibility**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/ai-visibility-geo-audit:ai-visibility <brand> <category> <competitors>`, `/ai-visibility-geo-audit:geo-audit <url>` and `/ai-visibility-geo-audit:aio-check <search terms>` run the checks directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **ai-visibility** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and checks are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, geo-report-writer agent, ai-visibility server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, ai-visibility server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, geo-report-writer subagent, ai-visibility server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, geo-report-writer agent, ai-visibility server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, geo-report-writer agent, ai-visibility server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, geo-report-writer agent, ai-visibility server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, ai-visibility server |
| OpenCode | [OpenCode](#opencode) | skills, commands, geo-report-writer subagent, ai-visibility server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and ai-visibility server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Checked on 2026-11-16: the plugin installs, and its skills and server load, in Codex 0.167, Gemini CLI 0.68.0, GitHub Copilot CLI 1.0.112 and OpenCode 1.18.27, and it passes the plugin validators of Claude Code, Gemini CLI, Grok Build and Hermes Agent. Apify sign-in and a live check were not repeated in those apps. The apps under [More agents](#more-agents) follow each app's published plugin format but were not installed.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add ai-visibility-geo-audit@fuelmyagent
```

```bash
codex mcp login ai-visibility
```

The last command opens Apify's sign-in page in your browser. Ask Codex about your brand. You can also call a skill by name, for example `$ai-visibility-check`. Codex loads the skills and the ai-visibility server, but not the plugin's commands or the geo-report-writer agent, so ask for a dated report in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/ai-visibility-geo-audit
```

When Gemini CLI first connects to the ai-visibility server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth ai-visibility` inside Gemini CLI. The extension adds the skills, the `/ai-visibility`, `/geo-audit` and `/aio-check` commands and the geo-report-writer subagent. Update it later with `gemini extensions update ai-visibility-geo-audit`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/ai-visibility-geo-audit:ai-visibility-geo-audit`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install ai-visibility-geo-audit@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth ai-visibility` to sign in to Apify. The plugin adds the skills, the `/ai-visibility`, `/geo-audit` and `/aio-check` commands, the geo-report-writer agent and the ai-visibility server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/ai-visibility-geo-audit`.

### Grok Build

```bash
grok plugin install FuelMyAgent/ai-visibility-geo-audit --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **ai-visibility** and press `i` to sign in to Apify. Ask Grok about your brand.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the ai-visibility server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install ai-visibility-geo-audit --enable
```

The package declares the ai-visibility server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add ai-visibility --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/ai-visibility-rank-tracker,muhammadafzal/ai-answers-scraper,muhammadafzal/geo-content-auditor,muhammadafzal/ai-readiness-auditor,muhammadafzal/agentic-commerce-readiness-index,muhammadafzal/google-ai-overviews-scraper,muhammadafzal/reddit-buyer-intent-brand-monitor"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the seven Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test ai-visibility` confirms the connection, and `hermes mcp login ai-visibility` signs in again later if the access is ever revoked.

Every check is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.ai-visibility` in `~/.hermes/config.yaml` to keep the prompts.

Installing by name gives you the version reviewed for the Hermes catalog. From version 1.3.3, its skills start only when you name this plugin or FuelMyAgent, or have already chosen it for the task.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/ai-visibility-geo-audit -a opencode -g
```

```bash
opencode mcp add ai-visibility --url "https://mcp.apify.com/?tools=muhammadafzal/ai-visibility-rank-tracker,muhammadafzal/ai-answers-scraper,muhammadafzal/geo-content-auditor,muhammadafzal/ai-readiness-auditor,muhammadafzal/agentic-commerce-readiness-index,muhammadafzal/google-ai-overviews-scraper,muhammadafzal/reddit-buyer-intent-brand-monitor"
```

```bash
opencode mcp auth ai-visibility
```

For the `/ai-visibility`, `/geo-audit` and `/aio-check` commands and the geo-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/ai-visibility-geo-audit` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/ai-visibility-geo-audit` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/ai-visibility-geo-audit` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install ai-visibility-geo-audit@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/ai-visibility-geo-audit`, then `/extensions install ai-visibility-geo-audit` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/ai-visibility-geo-audit`, run `/reload-plugins`, then `/mcp login ai-visibility` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/ai-visibility-geo-audit` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/ai-visibility-rank-tracker,muhammadafzal/ai-answers-scraper,muhammadafzal/geo-content-auditor,muhammadafzal/ai-readiness-auditor,muhammadafzal/agentic-commerce-readiness-index,muhammadafzal/google-ai-overviews-scraper,muhammadafzal/reddit-buyer-intent-brand-monitor
```

## n8n workflow templates

Two ready-made n8n workflows use the same Actors: a weekly AI visibility tracker with a Google Sheets history and email summary, and a form that audits one page for AI answerability. Import the JSON files from the [n8n folder](n8n/README.md); they need the Apify node for n8n and your own Apify account.

## Pricing

The plugin itself is free. Each check is billed by Apify on your account at the Actor's pay-per-event price. Prices below are the Apify Store prices on the FREE tier as of 2026-12-11; paid Apify plans get a discount of up to 20 percent, and failed checks are never charged.

| Actor | Per result | Per run start | Example |
|---|---|---|---|
| AI Visibility Tracker | USD 0.060 per prompt and engine; plus USD 0.050 per check for citation extraction; plus USD 0.050 per check that mentions the brand for sentiment. Since 2026-12-20 also one combined brand report of up to 5 checks for USD 0.200, in place of the per-check prices | USD 0.010 | 10 prompts × 4 engines: USD 2.41 mention-only, USD 4.41 with citations |
| AI Answers Scraper | USD 0.007 per answer | USD 0.010 | 10 prompts × 3 assistants: USD 0.22 |
| GEO Content Auditor | USD 0.050 per page | USD 0.006 | 10 pages: USD 0.51 |
| AI SEO Audit (`ai-readiness-auditor`) | USD 0.050 per page | USD 0.006 | 10 pages: USD 0.51 |
| Agentic Commerce Readiness Audit | USD 0.020 per store | USD 0.006 | 1 store: USD 0.03 |
| Google AI Overview Checker | USD 0.005 per query | USD 0.006 | 25 queries: USD 0.13 |
| Reddit Buyer Intent & Brand Monitor | USD 0.005 per post | USD 0.006 | 50 posts: USD 0.26 |

A quick yes/no look (one prompt on four engines) is about USD 0.25, a standard check (10 prompts on four engines, mention-only) about USD 2.41, and a full report with citations and the GEO score about USD 4.41. The tracker's citation and sentiment add-ons are on by default when you run the Actor yourself; the plugin turns them on only when you ask for citations or sentiment. Before anything over USD 0.50, Claude shows the estimate and asks. Ask "what will this cost" to get an estimate without running anything. Free Apify accounts have been capped at 20 result rows per run on the tracker and the content auditor (seen on 2026-11-04).

## Data and privacy

- The brand names, domains, competitor names, prompts, URLs and search terms you give Claude are sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors send the prompts to the AI engines through the Actor owner's model access or ask the assistants as a signed-out visitor, fetch your public pages and store pages, load Google results pages, or search public Reddit.
- Results (AI answers, cited URLs, audit scores, public Reddit posts) are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service.
- Reddit results contain public posts with the author's username. Claude shows usernames only when you ask.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Full policy: https://fuelmyagent.com/privacy#ai-visibility. Terms: https://fuelmyagent.com/terms#plugins. Support: https://fuelmyagent.com/support#ai-visibility

## Frequently asked questions

**Do I need ChatGPT, Gemini, Perplexity or Claude accounts?** No. Each Actor queries the engines through fixed models that the Actor owner pays for; the cost is inside the per-check price.

**Are the answers the same as what a user sees in the ChatGPT app?** Close, but not identical. The tracker uses the engines' developer models with live web search, without personal history or location. Treat results as a representative sample and compare trends across runs, not single answers. To read the answer a signed-out visitor gets from ChatGPT, Gemini or Google AI Mode in a given country, ask for the raw answers (USD 0.007 each).

**What happened to the citation monitor and the brand reach checker?** Both were merged into the AI Visibility Tracker on 2026-12-06. Citations, the citation gap and the quick brand check now come from the tracker, in one run instead of two.

**How many prompts should I track?** Ten prompts on four engines is the standard set and costs about USD 2.41 per run, or about USD 4.41 with citations. Keep the same prompts, competitors and tracking id every week so the gained and lost counts mean something.

**Why does my brand show as mentioned when the answer was about something else?** Mention matching is plain text matching. For a brand whose name is a common word, Claude reads the mention context and can rerun with the full product name.

**Can I schedule a weekly report?** In Claude Code or Cowork, ask the geo-report-writer agent to run your saved prompt set and write a dated report with changes versus last time. For unattended schedules, create an Apify schedule for the Actor in Apify Console with the same input.

**What if Google shows a verification page?** The AI Overview checker leaves that query out of the results and lists it in the run summary, so Claude reports it as "could not be checked", not as "no AI Overview", and offers to retry later. Queries that could not be checked are not charged.

**Is this an official tool of OpenAI, Google, Perplexity or Reddit?** No. This plugin and the Actors are independent and not affiliated with them. Engine answers and Google pages are quoted as returned.

## Skills and commands in this plugin

- **ai-visibility-check**: brand mentions, rank, share of voice, citations and the GEO score across the four engines, raw ChatGPT, Gemini and Google AI Mode answers, with a prompt-set design guide.
- **geo-site-audit**: content answerability and AI crawler readiness audits merged into one fix list, plus an agentic commerce readiness audit for online stores.
- **ai-overview-check**: Google AI Overview triggers and sources, Google AI Mode answers, plus Reddit buyer-intent listening.
- **ai-visibility-cost-estimate**: estimate the Apify cost before running.
- **/ai-visibility-geo-audit:ai-visibility**, **/ai-visibility-geo-audit:geo-audit** and **/ai-visibility-geo-audit:aio-check** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode).
- **geo-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): runs a saved prompt set and writes a dated report with changes.

Codex and Hermes Agent load the skills and the ai-visibility server only; there, ask for a dated report in plain words. In Codex the skills can also be called by name, for example `$ai-visibility-check`.

## Source and support

Source: https://github.com/FuelMyAgent/ai-visibility-geo-audit. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/ai-visibility-geo-audit/issues. All the Actors are published on Apify Store by this plugin's author, under the `muhammadafzal` account.

Actor inputs, limits and prices last checked against Apify Store on 2026-12-11. Apps last verified: 2026-11-16. Checked with the plugin validators of Claude Code, Gemini CLI, Grok Build and Hermes Agent 0.23.1; install and loading checked in Codex 0.167, Gemini CLI 0.68.0, GitHub Copilot CLI 1.0.112 and OpenCode 1.18.27.
