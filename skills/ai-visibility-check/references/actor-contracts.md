# Actor contracts

Inputs, limits, dataset fields and prices were checked against each Actor's published input schema, dataset schema, price list and README on 2026-12-11. Notes marked "observed" come from live runs through this plugin on 2026-11-04. Prices are Apify Store pay-per-event prices on the FREE tier; paid Apify plans pay 2.5 to 20 percent less. Only results written to the dataset are charged, plus one start event per started GB of run memory (every Actor here starts with 512 MB or less, so one start event per run).

All Actors belong to Apify user `muhammadafzal`. An Actor's own tool is named after the Actor ID with `/` replaced by `--`, for example `muhammadafzal--ai-visibility-rank-tracker` (some apps add a server prefix, turn hyphens into underscores, or shorten a long name and add a suffix; match on the start of the Actor slug). Where no such tool exists, start the Actor with `call-actor`: `actor` is the full name `muhammadafzal/<slug>` and `input` is the input shown below. Either tool returns the run (`runId`, `status`, `storages.datasets.default.id`, `storages.keyValueStores.default.id`), not the rows. If a tool response already includes dataset items, use them; otherwise fetch them with `get-dataset-items`.

Run options (`memory`, `timeout`, `maxTotalChargeUsd`) go in the tool's `callOptions`, never inside `input`.

## Shared rules

- Send only the fields listed below in `input`. Every Actor handles its own network routing and its own AI model access internally, so no other fields are needed and the user never supplies an AI account.
- The rank tracker's four engines are always spelled `perplexity`, `chatgpt`, `claude`, `gemini` (lowercase) in input and in dataset rows. The answers scraper has its own three codes: `googleAiMode`, `chatgpt`, `gemini`.
- AI answers change between runs and days. Report one run as a snapshot and only call something a trend after two or more runs with the same `trackingId` and the same prompt list.
- A row whose `error` field is filled was not charged. Count it as "check failed", never as "not mentioned".
- Free Apify accounts were capped at 20 result rows per run on the rank tracker and the content auditor (observed 2026-11-04; the current READMEs no longer state a cap). If exactly 20 rows come back from a larger request on a free account, treat it as that cap.
- Always compute a cost from the prices in this file. A run response can include usage or cost fields (for example `usageTotalUsd`); those depend on the account and its plan, so never report them as the cost.

---

## Rank tracker: `ai-visibility-rank-tracker`

What it does: asks each engine each prompt and records, per prompt and engine, whether the brand is mentioned, its position among the tracked brands, share of voice, the cited URLs and domains, a light sentiment label and what changed since the previous run with the same `trackingId`. Each run also writes a 0 to 100 GEO score with prioritized fixes. Since 2026-12-06 it also does the work of the publisher's retired citation monitor and brand reach checker Actors, so every depth of the visibility check is this one Actor with different inputs.

Price per successful prompt-engine check: USD 0.060 (GOLD 0.048). Add-ons: USD 0.050 per successful check when `extractCitations` is true (GOLD 0.040), and USD 0.050 per check that mentions the brand when `analyzeSentiment` is true (GOLD 0.040). Start USD 0.010 (default 256 MB, one event). So a mention-only check costs USD 0.060, a check with citations USD 0.110, and a check with both add-ons up to USD 0.160. The GEO score, recommendations, competitor domains, answer text and HTML report add no charge. Failed checks are saved with `error` and not charged.

Limits: 1 to 200 prompts per run (`maxPrompts`), each unique prompt on every selected engine. Up to four checks run at once and rows keep prompt order; each check has a 90-second timeout and up to two retries. The default run timeout is 300 seconds, and the Actor stops cleanly when it is reached (`SUMMARY.run_stop: "time-limit"`), so pass `callOptions.timeout: 900` for more than 20 checks and `1800` for more than 100.

Input:
```json
{
  "brandName": "Notion",
  "brandDomain": "notion.so",
  "industry": "productivity software",
  "prompts": ["What is the best note-taking app for teams?"],
  "platforms": ["perplexity", "chatgpt", "claude", "gemini"],
  "competitors": ["Evernote", "Obsidian", "Coda"],
  "competitorDomains": ["evernote.com", "obsidian.md", "coda.io"],
  "extractCitations": false,
  "analyzeSentiment": false,
  "trackingId": "notion-productivity",
  "useWebSearch": true,
  "maxPrompts": 25
}
```
- `brandName` is required. Put the domain in `brandDomain` (registrable domain without `https://` or `www.`), never in `brandName`. `brandDomain` is what turns on detection of the brand's own citations.
- `extractCitations` and `analyzeSentiment` both default to **true** in the Actor. Always send both explicitly: `false` and `false` for a mention-only check, `extractCitations: true` for the citation-level check, `analyzeSentiment: true` only when the user asks about sentiment.
- `competitors` are brand names (for position and share of voice); `competitorDomains` are their websites (for `competitor_domains_cited` and the citation gap). Send `competitorDomains` whenever `extractCitations` is true.
- `prompts` empty means the Actor writes three or four prompts from `industry` or the brand name; always send explicit prompts so runs are comparable (see prompt-set-design.md). Repeated prompts are checked once.
- `maxPrompts` caps checks for cost control (1 to 200, default 25); set it to the length of `prompts`.
- `platforms` defaults to all four engines. For one engine send one, for example `["chatgpt"]`.
- `trackingId` must stay identical across runs for the gained and lost comparison to work. Use `<brand-slug>-<category-slug>`. History lives in a named key-value store `ai-rank-history-<trackingId>` in the user's Apify account; a new `trackingId` starts a new history. Runs made with the retired Actors before 2026-12-06 do not carry over.
- `useWebSearch` (default true) grounds ChatGPT, Claude and Gemini in live web results; Perplexity always searches. Same price either way.
- Optional, no extra charge: `includeAnswerText: true` adds the full answer (up to 20,000 characters) to each row as `answer_text`; `generateHtmlReport: true` saves a shareable HTML report under the key `REPORT`. Leave both off unless the user asks.
- `mode` defaults to `"checks"` (the rows described here). Do not send it; see "Brand report mode" below.

Dataset row (snake_case), one per prompt and engine, `record_type: "check"`:
- Identity: `brand`, `brand_domain`, `engine`, `model_used` (neutral label such as `fixed-ai-model`; null for a failed check), `prompt`, `checked_at`, `error`.
- Mentions: `mentioned` (bool), `mention_count` (answer sentences that name the brand), `mention_context` (first such sentence), `position` (int or null: rank by first appearance among the brand plus the competitors sent), `share_of_voice` (0 to 100 or null), `competitors_mentioned[]`, `sentiment` (`positive` | `neutral` | `negative` | null), `topic_keywords[]`.
- Citations (filled when `extractCitations` is true): `cited` (bool), `brand_cited_url`, `citations[]` (URLs), `citation_domains[]` (unique, without `www.`), `competitor_domains_cited[]`, `new_domains[]` and `lost_domains[]` (versus the previous run for the same prompt and engine; on the first run every cited domain is new), `previous_cited` (null on the first run), `citation_status` (`new` | `absent` | `gained` | `lost` | `unchanged` | `error`).
- Changes: `previous_mentioned`, `previous_position`, `position_change` (positive means moved up), `visibility_status` (`new` | `gained` | `lost` | `improved` | `declined` | `unchanged` | `absent` | `error`).
- `answer_text`: null unless `includeAnswerText` was on.

Key-value record `SUMMARY`:
- Run: `brand`, `tracking_id`, `mode`, `checked_at`, `checks_planned` (unique prompts × engines), `checks_total`, `checks_successful`, `checks_failed`, `checks_not_run`, `duplicate_prompts_skipped`, `run_stop` (`completed` | `charge-limit` | `time-limit` | `provider-access`), `stop_reason` (null, or the AI access error that stopped the run early).
- Visibility: `visibility_score` (percent of successful checks that mentioned the brand), `checks_mentioned`, `avg_position`, `avg_share_of_voice`, `gained`, `lost`, `improved`, `declined`, `per_engine` (object: engine to its check and mention counts).
- Citations: `cited_count`, `citation_rate` (percent of successful checks citing the brand domain; null without `brandDomain`), `citation_gained`, `citation_lost`, `top_cited_domains[]` (domain with count and share of checks), `citation_gap_domains[]` (domains cited more often than the brand's).
- GEO score: `geo_score` (0 to 100, weighted: visibility 25 percent, citations 20, sentiment 15, position 20, prompt coverage 20; null without a successful check), `score_breakdown` (each sub-score with its weight), `recommendations` (a summary line and items with category, severity, finding, action, impact and signals).

When `run_stop` is not `completed`, the checks already saved stay valid and `checks_not_run` were neither written nor charged.

Data-quality rules:
- Brand matching is plain case-insensitive text matching, so a short or generic brand name (for example "Notion" matches the word "notion") can produce false mentions; when the brand name is a common word, read `mention_context` before reporting a mention.
- Sentiment and topic keywords come from word lists, not a model; present sentiment as a light signal.
- `position` is relative to the competitor list you sent, not to every brand in the answer.
- In a mention-only run the citation fields are empty and `cited` reflects only a domain named in the answer text, so do not report "not cited" from it. Report citations, the citation rate and the GEO score only from a run with `extractCitations: true`; without citation or sentiment data two of the score's five parts have nothing behind them.
- An answer with zero citations is a valid charged check, not an error. ChatGPT returned 2 citations and Perplexity usually returns 5 to 10 (observed), so compare citation rates per engine, not across engines.
- Answers come from fixed API models with web grounding, not from signed-in consumer apps, so they can differ from what a logged-in user sees. For the consumer answer itself, use the answers scraper below.

### Brand report mode (announced for 2026-12-20)

The publisher lists a second output mode, `mode: "report"`, as available from 2026-12-20: one combined dataset record (`record_type: "report"`) built from at most 5 checks (5 prompts on one engine, 2 on two, 1 on three or four), with `visibility_score` (0 to 100: 70 percent mention rate, 30 percent citation rate), `overall_visible`, `mention_rate`, `citation_rate`, `geo_score`, `avg_position`, `top_cited_domains[]`, `check_results[]`, up to four `recommendations[]` and `warnings[]`. It is billed as one report event of USD 0.200 (GOLD 0.160) plus the start event, in place of the per-check events: about USD 0.21 per run. The report event is in a price list that takes effect on 2026-12-20 and could not be tested on 2026-12-11, so do not send `mode: "report"` before 2026-12-20. From that date it is an alternative for the quick look when the user wants a one-record brand summary; if a run with it is rejected, fall back to per-check rows.

---

## Answers scraper: `ai-answers-scraper`

What it does: sends each prompt to ChatGPT, Gemini and Google AI Mode as a signed-out visitor would and returns the raw answer with the sources it cites, one row per prompt and assistant. It does not score anything: no mention flags, positions or share of voice. Use it to read answers, list their sources, compare assistants, ask from another country, or check Google AI Mode. Perplexity, Claude and Bing Copilot are not offered.

Price: USD 0.007 per delivered answer (GOLD 0.0056), start USD 0.010 (default 256 MB, one event). An assistant that fails or returns an empty answer is not charged. Up to 50 answers per run: `prompts` (1 to 50, up to 4,000 characters each) × `assistants` (1 to 3) may not exceed 50. Duplicate prompts are sent once. Google AI Mode answers in about 12 to 40 seconds, Gemini in under 2 minutes, ChatGPT in 40 seconds to 6 minutes; the run waits at most 7 minutes for any one answer. Run timeout default 600 s, so pass `callOptions.timeout: 1800` when `chatgpt` is selected with more than 5 prompts or the run asks for more than 20 answers.

Input:
```json
{
  "prompts": ["What is the best CRM for a small business?"],
  "assistants": ["googleAiMode", "chatgpt", "gemini"],
  "chatgptWebSearch": true,
  "country": "US"
}
```
- `prompts` is required. Write each one exactly as a person would type it.
- `assistants` defaults to `["googleAiMode"]`; send the ones the user asked about.
- `chatgptWebSearch` (default true): on, ChatGPT searches the web and cites sources; off, it answers from model knowledge and usually cites nothing.
- `country` is a two-letter code in capitals (`US`, `GB`, `DE`, `FR`, `IN`, `BR`, `JP`), default `US`. One country per run.

Dataset row (camelCase), one per prompt and assistant: `prompt`, `promptPosition` (1-based), `assistant` (`googleAiMode` | `chatgpt` | `gemini`), `assistantName`, `country`, `chatgptWebSearch` (ChatGPT rows; null otherwise), `answerText` (plain text; sponsored units removed), `answerMarkdown` (ChatGPT and Gemini; null for Google AI Mode), `model` (when the assistant reports one), `citations[]` of `{url, title, domain, sourceName, citedText}` (sources cited inline), `sources[]` of `{url, title, domain, sourceName}` (every source listed with the answer, deduplicated by URL), `relatedQueries[]` (Gemini's follow-up questions), `sponsoredResults[]` of `{title, url, domain, advertiser, price, currency, description}` (shown next to a ChatGPT answer; usually empty), `citationCount`, `sourceCount`, `requestedAt`, `answeredAt`, `responseSeconds`.

Key-value record `OUTPUT`: run status (`SUCCEEDED` | `PARTIAL` | `EMPTY` | `FAILED`), the delivered count, counts per assistant, the outcome of every prompt and assistant (`delivered`, `no-answer`, `faulted`, `expired`, `timed-out`, `rejected`, `failed`, `not-processed`, `skipped`) with reasons, invalid or duplicate prompts, the stop reason and warnings. Its key names are not published; read the record as returned.

Data-quality rules: Google AI Mode citations can be Google redirect links with `domain: null`; name such a source by its `sourceName`. To say whether a brand appears, read `answerText` yourself and quote the sentence; do not present your own count as the Actor's score. Answers are fresh on every request and asked without an account, so they can differ from the user's own app session.

---

## GEO content auditor: `geo-content-auditor`

What it does: fetches each listed page once and scores AI answerability 0 to 100 on a rubric with five sub-scores (structure max 30, facts 25, entity 20, readability 15, authority 10), with issues, quick wins, missing schema types and suggested Q&A pairs. Optional prompt-fit score against the user's target prompts.

Price: USD 0.050 per audited page (GOLD 0.040), start USD 0.006 (default 512 MB, one event). Up to 50 pages per run (`maxPages`, default 10). A single page takes about 10 seconds and pages are audited in parallel (the publisher reports a 20-page run in 39 seconds). Run timeout default 300 s. A page that cannot be loaded (including HTTP 400 or higher), has no title, headings or text, or fails the AI step is not charged.

Input:
```json
{
  "startUrls": [{ "url": "https://example.com/pricing" }],
  "brandName": "Example",
  "targetPrompts": ["What is the best X for Y?"],
  "maxPages": 10
}
```
- `startUrls` is required and uses the `{url}` object form. It audits only the URLs listed; it does not crawl. Duplicates are skipped.
- Set `maxPages` to the number of URLs sent; extra URLs are ignored and not charged.
- `brandName` and `targetPrompts` are optional. Without target prompts `prompt_fit_score` is null.

Dataset row (snake_case): `url`, `page_title`, `ai_answerability_score` (null when the audit failed), `structure_score`, `facts_score`, `entity_score`, `readability_score`, `authority_score`, `grade` (A 90 to 100, B 75 to 89, C 60 to 74, D 40 to 59, F below 40), `strengths[]`, `issues[]` (prioritized), `quick_wins[]` (top 3), `missing_schema_types[]` (types the page already declares are left out), `suggested_qa_pairs[]` of `{question, answer_hint}`, `llms_txt_present`, `has_json_ld`, `word_count`, `prompt_fit_score` (null without target prompts), `model` (a label such as `built-in-ai-2026-10`), `error`, `audited_at`.

Key-value record `SUMMARY`: `brand_name`, `pages_audited`, `successful_audits`, `site_ai_answerability_score` (average), `site_grade`, `top_issues[]` (up to 10, by frequency), `quick_wins[]` (up to 10), `priority_pages[]` of `{url, ai_answerability_score, grade}` (lowest five), `pages_with_json_ld`, `pages_with_llms_txt`, `missing_schema_summary[]` of `{schemaType, count}`, `failed_urls[]` of `{url, error}`, `model`, `checked_at`, and the stop reason when the run ended early.

Data-quality rule: scores are rubric judgments by a model and can move a few points between runs; treat a difference under 5 points as noise. The audit reads the HTML the server sends (no JavaScript rendering), the first 3,000 characters of body text and up to 30 headings, so very long pages are scored on their opening. A high score does not mean AI assistants will cite the page.

---

## AI readiness auditor: `ai-readiness-auditor`

What it does: a rule-based technical audit (no AI model) of how discoverable pages are to AI crawlers and search engines: robots.txt rules for GPTBot, ChatGPT-User, Google-Extended, ClaudeBot and PerplexityBot, `/llms.txt`, XML sitemap, whether the site serves Markdown to agents, JSON-LD types, metadata, canonical, indexability, readable word count and response time, with coded findings and a 0 to 100 score across seven categories. Can follow same-origin links to audit more of the site. Its Apify Store title is "AI SEO Audit".

Price: USD 0.050 per audited page (GOLD 0.040), start USD 0.006 (default 512 MB, one event). `startUrls` holds 1 to 20 URLs; `maxPages` 1 to 100 caps the charged pages across the whole run (default 5, and at least the number of start URLs); `maxDepth` 0 to 3 (default 1) follows same-origin links; `includeSitemapUrls` (default true) fills the queue from the sitemap (for a sitemap index, the first three child sitemaps). Up to 3 pages are fetched at once. Run timeout default 300 s, so for more than 20 pages set `callOptions.timeout` to 900. A default single page took about 4 seconds. Non-HTML pages, HTTP errors, robots-blocked pages and fetch failures produce a warning and no charge; two URLs that redirect to the same page are charged once. A run with zero delivered audits ends FAILED; still read `OUTPUT`.

Input:
```json
{
  "startUrls": [{ "url": "https://example.com/" }],
  "maxPages": 5,
  "maxDepth": 1,
  "respectRobotsTxt": true,
  "includeSitemapUrls": true,
  "requestTimeoutSecs": 20
}
```
- For "audit these exact pages" send the URLs with `maxDepth: 0`, `includeSitemapUrls: false` and `maxPages` equal to the URL count. For "audit my site" send the homepage with `maxDepth: 1` and `maxPages` 10 to 25.
- `requestTimeoutSecs` is 5 to 60 per request (default 20). Private, local and login-protected addresses are rejected before any request.

Dataset row (camelCase): `url`, `finalUrl`, `outcome` (`data` in saved rows), `statusCode`, `contentType`, `auditedAt`, `responseTimeMs`, `overallScore` (0 to 100), `grade` (A 90 and up, B 80 to 89, C 70 to 79, D 60 to 69, F below 60), `categoryScores` `{crawlability, aiDiscoverability, metadata, structuredData, content, accessibility, performance}` each 0 to 100 (weights 22, 18, 14, 14, 14, 10 and 8 percent), `title`, `metaDescription`, `canonicalUrl`, `language`, `wordCount`, `indexable`, `robotsAllowed`, `llmsTxtStatus` and `sitemapStatus` (`present` | `missing` | `unreachable`), `markdownNegotiation` (`served` | `not-served` | `unreachable` | `not-checked`; checked once per site, reported but not scored), `aiBotAccess` `{GPTBot, ChatGPT-User, Google-Extended, ClaudeBot, PerplexityBot}` each `allowed` | `blocked` | `unspecified`, `structuredDataTypes[]`, `findings[]` of `{code, category, severity (critical | high | medium | low | info), message, recommendation, evidence}`, `discoveredUrls[]` (up to 50).

Key-value record `OUTPUT`: `outcome` (`data` | `blocked` | `empty` | `rejected`), `summary` (text), `deliveredAudits`, `datasetItemCount`, `chargedPageAuditEvents`, `startEventCount`, `warningCount`, `warnings[]` of `{url, kind (blocked | robots-blocked | fetch-failed | rejected-url | duplicate-redirect | input-rejected), message}`, `sites[]` of `{origin, robotsStatus, sitemapStatus, sitemapUrl, llmsTxtStatus, llmsTxtUrl, aiBotAccess}` plus the site's Markdown status, `stoppedByChargeLimit`, `completedAt`.

Data-quality rules: `aiBotAccess` reports `unspecified` when robots.txt has only wildcard rules, which usually means the AI crawlers are allowed by the wildcard; say "no explicit rule" rather than "blocked". Content rendered by JavaScript after load is not seen, so a low `wordCount` on a JavaScript-heavy site is a measurement limit, and you should say so. The performance category is response time, HTML size and script count, not Core Web Vitals. Finding codes are stable (for example `BREADCRUMB_SCHEMA_MISSING`, `SCRIPT_COUNT_HIGH`, `FRESHNESS_SIGNAL_MISSING`); group findings by `severity` then `category`.

---

## Agentic commerce readiness audit: `agentic-commerce-readiness-index`

What it does: checks whether AI shopping agents can find, read and eventually check out from an online store, using only what the storefront publishes: the Universal Commerce Protocol profile at `/.well-known/ucp`, the Agentic Commerce Protocol discovery file at `/.well-known/acp.json`, schema.org Product JSON-LD on sampled product pages, policy pages and basic crawl access. Returns one 100-point report per store. It never creates a cart, calls a checkout endpoint or handles payment data.

Price: USD 0.020 per store report (GOLD 0.016), start USD 0.006 (default 512 MB, one event). 1 to 20 stores per run; up to three are audited at once and reports keep the input order. A 5-page sample took 11 to 12 seconds per store (publisher's test). Run timeout default 600 s. A report is charged when it is saved, including a `blocked` report for a store whose homepage refused the audit. Rejected inputs (`http://` URLs, IP addresses, single-word hosts, URLs with a username or password) produce no report and no charge; exact duplicates are audited once.

Input:
```json
{
  "startUrls": [{ "url": "https://www.example-store.com" }],
  "maxPagesPerSite": 8,
  "requestTimeoutSecs": 12,
  "checkProtocolResources": true
}
```
- `startUrls` is required: 1 to 20 public HTTPS store URLs in the `{url}` object form. A bare domain is upgraded to HTTPS.
- `maxPagesPerSite` is the HTML sample per store, 1 to 20 (default 8). Product-like links are visited first. It is a sample, not a crawl: raise it to 15 or 20 when the product checks fail on a store that clearly has products.
- `requestTimeoutSecs` is 5 to 30 per request (default 12). `checkProtocolResources` (default true) validates a found UCP profile against the official schema for the version it declares.

Dataset row (camelCase), one per store: `requestedUrl`, `finalUrl`, `domain`, `outcome` (`complete` | `partial`: the UCP or ACP file has issues | `blocked`: the homepage could not be read), `readinessScore` (0 to 100), `readinessGrade` (A 90 to 100, B 75 to 89, C 60 to 74, D 40 to 59, F below 40), `categoryScores` `{ucp, acp, aiShopping, trust, technical}` beside `categoryMaximums` (30, 25, 20, 15, 10), `ucp` and `acp` objects (`discoveryUrl`, `found`, `httpStatus`, `valid`, `version`, the API endpoint, `capabilities[]`, `paymentHandlers[]`, `issues[]`), `pagesScanned`, `productPagesDetected`, `productJsonLdCount`, `findings[]` of `{code, category, severity (critical | high | medium | low | info), passed, title, details, recommendation, evidenceUrl, pointsAwarded, pointsPossible}` (all 37 checks, passed and failed), `topRecommendations[]` (up to 8 fixes, highest points first), `summary` (one line), `auditedAt`.

Key-value record `OUTPUT`: the run outcome, requested and delivered counts, warning count, average score and all reports.

Data-quality rules: a high score is not a certification for any AI platform's merchant program, and a low score only means the public evidence is missing. Product JSON-LD or links added by JavaScript after load are not seen. Full UCP points with zero product points usually means the sample missed the product pages, not that the store has no product schema. This Actor is also published with an HTTP server interface; through this plugin use its Actor tool with the run input above (a normal run includes platform usage in the event price), and if the tool response already contains the report, use it.

---

## Google AI Overview checker: `google-ai-overviews-scraper`

What it does: checks each Google search and records whether an AI Overview is shown, its text, bullets and titled sections, and the cited source pages with domains.

Price: USD 0.005 per query checked and saved to the dataset (GOLD 0.004), including queries where Google showed no AI Overview. Queries that could not be checked are not charged. Start USD 0.006 (default 256 MB, one event). Up to 25 queries per run (`queries` 1 to 25, each 2 to 300 characters; duplicates are checked once), one country and one language per run. A check takes up to about a minute per query (the publisher's 6-query run took 223 seconds). Run timeout default 900 s, so pass `callOptions.timeout: 1800` for more than 15 queries. If every query fails, the run ends FAILED; still read `SUMMARY`.

Input:
```json
{
  "queries": ["best crm for small business"],
  "countryCode": "us",
  "languageCode": "en"
}
```
- `countryCode` is a two-letter Google country code in lowercase (default `us`). `languageCode` is the Google interface language (default `en`; 2 to 8 characters, for example `de` or `pt-BR`). An unsupported code stops the run before any query is charged.

Dataset row (camelCase), one per checked query: `query`, `searchUrl`, `status` (`success` when an AI Overview was captured, `warning` when Google showed none or part of it could not be read), `overviewPresent` (bool), `overviewText` (null when none; can contain Google's `[Highlight start]` and `[Highlight end]` markers), `overviewBullets[]`, `overviewSections[]` of `{title, text}` (title null for the opening text), `sources[]` of `{title, url, domain, snippet, source}` (up to 20, in Google's order; `source` is the publisher name Google shows), `countryCode`, `languageCode`, `extractor` (`structured` | `none`), `warnings[]`, `scrapedAt`. `googleTitle` and `error` are null in current records.

Key-value record `SUMMARY`: run status, queries checked, AI Overviews found, failed or skipped queries with reasons, charged events, the stop reason and warnings. Its key names are not published; read the record as returned.

Data-quality rules: a query that Google refused or that could not be read has no dataset row; find it in `SUMMARY` and report it as "could not be checked", never as "no AI Overview". It was not charged; offer to retry it later. If a row's `warnings[]` mentions a challenge or unusual-traffic page (seen on 2026-11-04 with an earlier build), treat that row the same way. Only a row with `overviewPresent` true, or a `warning` row that says no AI Overview was shown, is evidence about whether an Overview exists. Strip the highlight markers before quoting `overviewText`. Google decides per query, country, language and moment, so two runs of the same query can differ.

---

## Reddit buyer-intent monitor: `reddit-buyer-intent-brand-monitor`

What it does: searches public Reddit posts for the given phrases (and for each brand name as its own search), returns matching posts with a 0 to 100 buyer-intent score and the intent signals found, and flags which queries and brands each post matched.

Price: USD 0.005 per delivered post (GOLD 0.004), start USD 0.006 (default 256 MB, one event). `maxResults` 1 to 500 unique posts across all searches (default 50). If you set a maximum total charge in `callOptions`, it must be at least USD 0.25 or the run is rejected (observed). Run timeout default 300 s. A run of 50 posts takes 30 to 90 seconds.

Input:
```json
{
  "queries": ["looking for a crm for a small team", "best crm for startups"],
  "brandNames": ["HubSpot"],
  "subreddits": ["smallbusiness", "startups"],
  "sort": "relevance",
  "timeframe": "month",
  "maxResults": 50
}
```
- `queries` are 2 to 200 characters each; `brandNames` 2 to 100.
- `sort`: `relevance` | `new` | `hot` | `top` | `comments`. The Actor's default is `new`, so always send `relevance` for buyer-intent listening; `new` returns the newest posts on Reddit regardless of fit (observed on 2026-11-04: with `new`, none of the returned posts matched the query).
- `timeframe`: `hour` | `day` | `week` | `month` | `year` | `all` (default `month`).
- `subreddits` are names without `r/`; empty searches all of Reddit.
- Each entry in `brandNames` is also run as a search query.
- `useFallback` (default true) lets the Actor use its fallback data route when Reddit's own search blocks or fails the request. Leave it out.

Dataset row (camelCase): `id`, `title`, `text` (title plus body, truncated), `author`, `subreddit`, `url`, `createdAt`, `score` (upvotes), `numComments`, `matchedQueries[]`, `matchedBrands[]`, `buyerIntentScore` (0 to 100), `intentSignals[]` (for example `active research`, `solution category`, `comparison`, `recommendation request`), `source` (`reddit-direct` | `fallback-route`), `scrapedAt`.

Key-value record `OUTPUT`: `delivered`, `routes` `{direct, provider}` (candidate counts per route), `warnings[]` (strings; "Reddit direct search returned HTTP 403; using the fallback data route" is normal and not an error), `queries[]` (including brand names), `brandNames[]`, `maxResults`, `scrapedAt`.

Data-quality rules: only rows with a non-empty `matchedQueries` or `matchedBrands`, or `buyerIntentScore` of 40 or more, are worth showing; list the rest only as a count. The score is a heuristic, not a purchase guarantee. Posts are public Reddit content with the author's username; show `author` only when the user asks who posted. `createdAt` is the post time, not the scrape time.

---

## Cost formula

cost = runs × start fee + charged results × per-result price.

Price table (FREE tier, 2026-12-11):

| Actor | Per result | Start per run |
|---|---|---|
| `ai-visibility-rank-tracker` | USD 0.060 per check; plus USD 0.050 per check with citation extraction; plus USD 0.050 per mentioned check with sentiment | USD 0.010 |
| `ai-answers-scraper` | USD 0.007 per answer | USD 0.010 |
| `geo-content-auditor` | USD 0.050 per page | USD 0.006 |
| `ai-readiness-auditor` | USD 0.050 per page | USD 0.006 |
| `agentic-commerce-readiness-index` | USD 0.020 per store | USD 0.006 |
| `google-ai-overviews-scraper` | USD 0.005 per query | USD 0.006 |
| `reddit-buyer-intent-brand-monitor` | USD 0.005 per post | USD 0.006 |

Reference figures on the FREE tier:
- Quick look, one prompt on four engines, mention-only: 4 × 0.060 + 0.010 = USD 0.25. On one engine: 0.060 + 0.010 = USD 0.07.
- Standard check, 10 prompts on 4 engines, mention-only: 40 × 0.060 + 0.010 = USD 2.41.
- Full check, the same set with citation extraction: 40 × 0.110 + 0.010 = USD 4.41. With sentiment too, worst case (brand mentioned in every answer): 40 × 0.160 + 0.010 = USD 6.41.
- Raw answers, 10 prompts on three assistants: 30 × 0.007 + 0.010 = USD 0.22. One answer: USD 0.017. A full run of 50 answers: USD 0.36.
- Content audit of 10 pages: 10 × 0.050 + 0.006 = USD 0.506. Readiness audit of 10 pages: USD 0.506. Both: USD 1.012.
- Agentic commerce audit: one store 0.020 + 0.006 = USD 0.026; 20 stores 20 × 0.020 + 0.006 = USD 0.406.
- 25 Google AI Overview queries: 25 × 0.005 + 0.006 = USD 0.131.
- 50 Reddit posts: 50 × 0.005 + 0.006 = USD 0.256.

Quote costs as "about", because failed checks are not charged and the user's Apify plan tier may be discounted.
