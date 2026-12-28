---
name: ai-overview-check
description: Find which Google searches show an AI Overview, what it says and which sources it cites, read Google AI Mode answers, and listen for buyer-intent conversations on Reddit. Use when the user asks "which searches trigger an AI Overview", "does Google show an AI Overview for X", "AI Overview sources", "SGE check", "what does Google AI Mode say about X", "AI Mode citations", "what does Google's AI say about my category", "where are buyers asking about <category> on Reddit", "Reddit mentions of my brand", "buyer intent posts", "social listening for AI visibility", or wants the Google and Reddit side of a GEO report.
---

# Google AI Overview, AI Mode and Reddit buyer-intent check

Three Actors on the **ai-visibility** MCP server (some apps call it a connector) cover this: `muhammadafzal--google-ai-overviews-scraper` (one row per Google query), `muhammadafzal--ai-answers-scraper` with its `googleAiMode` assistant (one row per Google AI Mode answer) and `muhammadafzal--reddit-buyer-intent-brand-monitor` (one row per Reddit post). Depending on the app, a tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. Read `../ai-visibility-check/references/actor-contracts.md` for their exact input and output before the first call in a conversation.

The paid Actors behind this skill are published on Apify by this plugin's author, FuelMyAgent (Apify user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account.

Why they belong together: AI Overviews and AI answer engines cite the same kind of sources, and Reddit threads are among the most cited. Knowing which searches show an Overview, which domains it cites, and where buyers ask for recommendations tells the user where to earn a mention.

An AI Overview is the summary box on a normal Google results page; AI Mode is Google's separate conversational search. Use the AI Overview checker for "does this search show an Overview"; use the AI Mode section below when the user names AI Mode or wants Google's full AI answer to a question.

## Steps

1. **Build the query list.**
   - For Google: take the user's search terms as typed by searchers (2 to 300 characters each), up to 25 per run. If the user gives a category instead, draft 10 to 20 searches across informational ("what is", "how to"), commercial ("best", "top", "vs", "alternatives") and brand terms, show them, and ask to confirm. Set `countryCode` (two letters, lowercase, default `us`) and `languageCode` (Google interface language such as `en`, `de` or `pt-BR`, default `en`) to the user's market.
   - For Reddit: 3 to 8 phrases a buyer would write ("looking for a <category>", "recommend a <category> for <audience>", "<competitor> alternative"), the brand name in `brandNames`, optional subreddits without `r/`, `sort: "relevance"`, `timeframe` `month` (or `year` for niche categories), `maxResults` 50.
   Run only the part the user asked for; run both for a "Google and Reddit" or "social listening" request.

2. **Estimate the cost**: Google USD 0.005 per query plus USD 0.006 start (25 queries about USD 0.13); Reddit USD 0.005 per post plus USD 0.006 start (50 posts about USD 0.26). State it; above USD 0.50 run only after the user confirms. Say it is billed to the user's own Apify account.

3. **Run** with the input shapes from the contract file, both Actors in parallel when both are wanted. A Google check takes up to about a minute per query, so pass `callOptions.timeout: 1800` for more than 15 queries. Do not set a maximum total charge on the Reddit run below USD 0.25; the Actor rejects it.

4. **Wait for every run**: `get-actor-run` with `waitSecs: 45` until the status is terminal. Allow about a minute per Google query (up to 8 polls for a few queries, up to 35 for a full run of 25); a Reddit run finishes within 3 polls.

5. **Fetch results**: `get-dataset-items` for each run (`limit` = queries, or `maxResults`), then `get-key-value-store-record` with `SUMMARY` (Google) and `OUTPUT` (Reddit). The Google run ends FAILED when every query failed; still read `SUMMARY`.

6. **Reconcile and classify.**
   - Google: every query appears once. Classify each as **AI Overview shown** (`overviewPresent: true`), **no AI Overview** (a `warning` row with `overviewPresent: false`), or **could not be checked** (the query has no dataset row and is listed in `SUMMARY` as failed or skipped, or its row carries a warning about a challenge or unusual-traffic page). "Could not be checked" is not evidence either way; queries without a row were not charged, so offer to retry them later.
   - Reddit: keep rows with a non-empty `matchedQueries` or `matchedBrands`, or `buyerIntentScore` of 40 or more; count the rest as "not relevant". The `OUTPUT.warnings` line about Reddit returning HTTP 403 and using the fallback data route is normal.

7. **Answer** in the format below and offer follow-ups: audit the user's page for a query whose Overview cites competitors (`geo-site-audit`), check the same question in Google AI Mode, or add the Reddit threads with the highest intent to an outreach or community plan.

## Google AI Mode

When the user asks what Google AI Mode answers, or which sites AI Mode cites:

1. Write the questions as a searcher would ask them, up to 50 per run.
2. Run `ai-answers-scraper` with `prompts`, `assistants: ["googleAiMode"]` and `country` (two letters in capitals, default `US`). Cost: USD 0.007 per answer plus USD 0.010 start (10 questions about USD 0.08). An answer takes 12 to 40 seconds.
3. Wait for the run, then read the dataset and the `OUTPUT` record. A question without a row returned no answer and was not charged.
4. Answer per question: a short excerpt of `answerText`, the cited sources (the `domain`, or `sourceName` when the link is a Google redirect and `domain` is null), whether the user's site is among them, and a source leaderboard across all questions, then the cost line.

To compare AI Mode with ChatGPT and Gemini on the same questions, follow "Raw answers and Google AI Mode" in the `ai-visibility-check` skill.

## Answer format

**Google**:
1. Summary line: N queries, X show an AI Overview, Y do not, Z could not be checked, country and language.
2. Table: Query, AI Overview (yes / no / not checked), Cited domains (first 3), Brand cited (yes when any source domain is the user's), First line of the Overview (shortened).
3. Source leaderboard: domains counted across all Overviews, most cited first, with the user's domain highlighted or "not cited anywhere" stated.
4. One line: "Apify cost: about USD X for N queries, billed to your Apify account." Count only the queries that have a dataset row, and work it out from the price table in the contract file, never from usage or cost fields in a run response.

**Reddit**:
1. Summary line: posts returned, relevant posts, posts that mention the brand, subreddits seen.
2. Table of relevant posts sorted by `buyerIntentScore` then `score`: Title (shortened, linked to `url`), Subreddit, Intent score and signals, Brands matched, Upvotes and comments, Posted.
3. Three patterns you see: recurring questions, competitors people recommend, subreddits worth joining.
4. The cost line.

Do not paste raw JSON. Quote Overview text, AI Mode answers and post text in short excerpts only, and remove Google's `[Highlight start]` and `[Highlight end]` markers from Overview text. Show Reddit usernames only when the user asks who posted.

## When things go wrong

- Authorization error or the ai-visibility server is not connected: ask the user to sign in to Apify (a free account works) for the ai-visibility server in their app's connector or MCP settings, then retry. In Claude this is the plugin's Connectors tab.
- Most Google queries could not be checked: Google is refusing automated requests at the moment; report the queries that did return, say the others were not charged, and suggest retrying in an hour or splitting into smaller runs.
- The Google run timed out with queries left: rerun the missing queries with `callOptions.timeout: 1800`.
- Reddit returns few relevant posts: widen `timeframe` to `year`, drop the subreddit filter, or rewrite the phrases in the words buyers use; `sort: "new"` returns unrelated recent posts, so never use it for intent listening.
