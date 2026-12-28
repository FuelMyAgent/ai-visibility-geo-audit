---
name: geo-site-audit
description: Audit web pages, sites and online stores for AI answerability, AI crawler readiness and AI shopping agent readiness, and produce a prioritized fix list. Use when the user asks for a "GEO audit", "AEO audit", "AI readiness audit", "AI SEO audit", "is my site ready for AI search", "why doesn't ChatGPT cite my site", "llms.txt check", "is GPTBot or ClaudeBot blocked", "AI crawler access", "structured data for AI", "make this page citable", "AI answerability score", "content audit for AI search", "is my store ready for AI shopping agents", "agentic commerce readiness", "UCP or ACP check", "product schema for ChatGPT shopping", or gives a URL or domain and asks how to improve its visibility in AI answers.
---

# GEO site audit

You audit pages with two Actors on the **ai-visibility** MCP server, which some apps call a connector (tool names `muhammadafzal--geo-content-auditor` and `muhammadafzal--ai-readiness-auditor`; an app may add a server prefix, use underscores in place of hyphens, or shorten them with a suffix, so match on the start of the slug), then merge their findings into one fix list. A third Actor, `muhammadafzal--agentic-commerce-readiness-index`, audits online stores for AI shopping agents. Read `../ai-visibility-check/references/actor-contracts.md` for the exact input and output of each before the first call in a conversation.

The paid Actors behind this skill are published on Apify by this plugin's author, FuelMyAgent (Apify user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account.

| Actor | Looks at | Produces |
|---|---|---|
| `geo-content-auditor` | The content of each listed page: question headings, facts, entity clarity, FAQ, Q&A fit to target prompts | AI answerability score 0 to 100 with five sub-scores, issues, quick wins, missing schema types, suggested Q&A pairs |
| `ai-readiness-auditor` | The technical side: robots.txt rules for AI crawlers, llms.txt, sitemap, Markdown for agents, JSON-LD, metadata, canonical, indexability, response time; can follow links across the site | AI readiness score 0 to 100 across seven categories, coded findings with severity |
| `agentic-commerce-readiness-index` | An online store's public signals for AI shopping agents: UCP profile, ACP discovery file, Product JSON-LD with price and availability, policy pages, crawl access | Readiness score out of 100 in five categories, every check with pass or fail, top recommendations |

Run the first two for a full audit. Run only the readiness auditor when the question is technical ("is ClaudeBot blocked", "do we have llms.txt"). Run only the content auditor when the user asks about one page's content or wants Q&A suggestions. Run the agentic commerce audit when the site is an online store and the user asks about AI shopping agents, agentic commerce, UCP, ACP, product schema for AI shopping or whether an assistant could buy from the store; see "Online stores" below. For a full audit of a store, offer it as an add-on (about USD 0.03).

## Steps

1. **Decide the page list.**
   - One or more specific URLs: audit exactly those. Content auditor `startUrls` = the list, `maxPages` = count. Readiness auditor `startUrls` = the list, `maxDepth: 0`, `includeSitemapUrls: false`, `maxPages` = count.
   - A domain or homepage ("audit my site"): readiness auditor with the homepage, `maxDepth: 1`, `includeSitemapUrls: true`, `maxPages: 10` (offer 25 for a bigger site). Then pick the pages that matter for AI answers (homepage, product or service pages, pricing, top guides, FAQ) for the content auditor, 5 to 10 URLs; ask the user which pages matter if the site is large.
   - If the user has target prompts (from the `ai-visibility-check` skill or stated), pass them as `targetPrompts` to the content auditor so each page gets a `prompt_fit_score`. Pass `brandName` too.

2. **Estimate the cost**: USD 0.050 per page per Actor plus USD 0.006 start per run. A 10-page full audit is about USD 1.01. A store audit is USD 0.020 per store plus USD 0.006. State it and, above USD 0.50, run only after the user confirms. Say it is billed to the user's own Apify account.

3. **Run both Actors in parallel** with the input shapes from the contract file. For readiness runs over 20 pages pass `callOptions.timeout: 900`.

4. **Wait for every run to finish**: `get-actor-run` with `waitSecs: 45`, repeat until the status is terminal, up to 8 times. Never report partial results as final without saying so.

5. **Fetch the results**: `get-dataset-items` for each run, then `get-key-value-store-record` with `SUMMARY` (content auditor) and `OUTPUT` (readiness auditor). The readiness run ends FAILED when no page could be audited; still read `OUTPUT.warnings` to explain why (blocked, robots-blocked, fetch-failed, rejected-url).

6. **Reconcile.** Every URL sent appears once in your answer. A content row with `error` filled, or a URL in `SUMMARY.failed_urls`, is "could not audit" and was not charged. Readiness pages that redirected to the same final page are one row.

7. **Build one fix list** by merging:
   - Readiness `findings` with severity `critical` or `high` first (blocked AI crawlers, noindex, missing sitemap, unreachable llms.txt, missing JSON-LD on important pages), then `medium`.
   - Content `quick_wins` and the top `issues` across pages, grouped by theme (definition near the top, FAQ section, labelled statistics, question-style headings, author and date, schema types).
   - `missing_schema_types` across pages and the site-level `missing_schema_summary`.
   - Keep each fix as: what to change, on which pages, why it matters for AI answers, and the expected effect on the score dimension.

## Answer format

1. Headline: site content score and grade (`SUMMARY.site_ai_answerability_score`, `site_grade`), site readiness (average `overallScore` and the worst grade), pages audited, pages that could not be audited.
2. Site-level signals table (from readiness `OUTPUT.sites`, the rows' `markdownNegotiation` and content `SUMMARY`): robots.txt, sitemap, llms.txt, whether the site serves Markdown to agents, AI crawler access for GPTBot, ChatGPT-User, Google-Extended, ClaudeBot, PerplexityBot (say "no explicit rule" for `unspecified`), pages with JSON-LD.
3. Per-page table: URL (shortened), Content score and grade, Readiness score and grade, Words, Top issue.
4. The fix list, numbered, highest impact first, at most 10 items, each 1 to 3 sentences. Mark the three quick wins.
5. For a single-page audit, add the suggested Q&A pairs as a ready-to-paste FAQ draft and the five sub-scores with their maximums.
6. One line: "Apify cost: about USD X for N page audits in M runs, billed to your Apify account." (count store reports the same way) Work it out from the price table in the contract file, never from usage or cost fields in a run response.
7. Offer next steps: re-audit after the fixes (scores move a few points between runs, so look for 10 or more), run the `ai-visibility-check` skill to see whether citations follow, or `ai-overview-check` for Google.

Do not paste raw JSON. Quote the page's own title when naming a page. Do not present the content auditor's score as a measurement of real AI citations; it is a rubric judgment.

## Online stores: agentic commerce readiness

This audit answers "can AI shopping agents find, read and check out from this store". It reads public files and pages only and never touches a cart or checkout.

1. Send the store's HTTPS address (1 to 20 stores per run, for example the user's store plus competitors) in `startUrls`, with `maxPagesPerSite: 8`. Cost: USD 0.020 per store plus USD 0.006 start, so one store is about USD 0.03 and 20 stores about USD 0.41.
2. Wait for the run, then read the dataset (one report per store) and the `OUTPUT` record. A store with `outcome: "blocked"` refused the audit; its report is still charged. An address rejected as input has no report and no charge.
3. Answer per store: `readinessScore` and `readinessGrade`; a table of the five categories with points earned against the maximum (UCP 30, ACP 25, AI shopping 20, trust 15, technical 10); whether a UCP profile and an ACP discovery file were found, with the version, capabilities and payment handlers they declare; pages sampled and product pages found; then the `topRecommendations`, with the failed `findings` of severity `critical` or `high` behind them. For several stores, lead with a comparison table (store, score, grade, UCP, ACP, product schema).
4. If the product checks failed on a store that clearly sells products and `productPagesDetected` is 0, say the sample missed the product pages and offer a rerun with `maxPagesPerSite: 20`.

Say that the score reflects public signals only: it is not a certification for any AI platform's merchant program, and a low score means the public evidence is missing, not that agents cannot buy from the store.

## When things go wrong

- Authorization error or the ai-visibility server is not connected: ask the user to sign in to Apify (a free account works) for the ai-visibility server in their app's connector or MCP settings, then retry. In Claude this is the plugin's Connectors tab.
- Readiness `OUTPUT.outcome` is `blocked` or warnings say `robots-blocked`: the site's robots.txt disallows generic crawlers or the server refused the request; report it as a finding in itself (AI crawlers will see the same) and audit the content with the content auditor only if the page is reachable.
- A page is JavaScript-rendered and `wordCount` is tiny: say the auditor reads the server HTML only, and that AI crawlers mostly do the same, which is itself a finding.
- Very long page: the content auditor scores the first 3,000 characters and 30 headings; say so when a long page scores low on facts.
- The `agentic-commerce-readiness-index` tool is missing from the server: the connection was made before that Actor was added. Ask the user to update the plugin and reconnect the ai-visibility server.
