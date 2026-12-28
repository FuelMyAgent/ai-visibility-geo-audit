# Changelog

## 1.3.3 (2026-12-28)

- The skills now start only when you name this plugin or FuelMyAgent, or have already chosen it for the task. Each skill's description begins with that condition, and its example requests ("does ChatGPT mention my brand" and the like) are gone. This covers the cost estimate too. The Actors, prices and steps are unchanged.
- The README and every skill now say who is paid: the author of this plugin publishes the paid Actors on Apify and is paid for every run.
- The README's price table now lists the AI Visibility Tracker's combined brand report, available since 2026-12-20: USD 0.200 for up to 5 checks, in place of the per-check prices.
- Hermes Agent: the README installs the plugin by its catalog name, which gives you the version reviewed for the Hermes catalog.

## 1.3.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install ai-visibility-geo-audit --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `ai-visibility-geo-audit@imzlab-ai-visibility` keeps working and updating. To switch, first run `claude plugin marketplace remove imzlab-ai-visibility`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- The skills, the agent and the manifests now name FuelMyAgent as the publisher everywhere.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.

## 1.3.1 (2026-12-17)

- The repository moved to the FuelMyAgent organization: https://github.com/FuelMyAgent/ai-visibility-geo-audit. GitHub redirects the old afzalbuilds address, so existing installs and clones keep working. The install commands in the README now use `FuelMyAgent/ai-visibility-geo-audit`. The marketplace name is unchanged, so the install id is still `ai-visibility-geo-audit@imzlab-ai-visibility`.
- The author and contact in every manifest are now FuelMyAgent, info@fuelmyagent.com and https://fuelmyagent.com, and the privacy, terms and support links point to fuelmyagent.com.

## 1.3.0 (2026-12-11)

- The AI Citation Monitor and AI Brand Reach Checker Actors were retired on 2026-12-06 and merged into the AI Visibility Tracker. The plugin no longer calls them: the quick look, the standard check and the citation-level check are now one Actor with different inputs, and the full check adds sources gained and lost and a 0 to 100 GEO score.
- Added raw answers from ChatGPT, Gemini and Google AI Mode with their cited sources (`ai-answers-scraper`), by country.
- Added an agentic commerce readiness audit for online stores: UCP profile, ACP discovery file, Product JSON-LD, policies and crawl access (`agentic-commerce-readiness-index`).
- Checked every Actor's inputs, limits and prices against its live Apify listing. The tracker's citation and sentiment add-ons now default to on, so the skills always send both flags; the Google AI Overview start fee is USD 0.006 and unreadable queries are not charged; the n8n weekly tracker template no longer sends the removed `webSearchResults` field.
- Recomputed every reference cost: quick look about USD 0.25, standard check USD 2.41, full check USD 4.41.
- If the plugin was connected before this version, disconnect and reconnect the `ai-visibility` server once so the new tools appear. A tracking history recorded with the retired Actors does not carry over.

## 1.2.0 (2026-11-16)

- Packaged for OpenAI Codex, Gemini CLI, GitHub Copilot and OpenCode.
- Added n8n workflow templates for AI visibility tracking and GEO page audits.

## 1.1.0 (2026-11-13)

- Packaged for Grok and Hermes Agent.

## 1.0.0 (2026-11-04)

- First release: AI visibility rank tracking, citation monitoring, GEO content and AI readiness audits, Google AI Overviews and Reddit listening.
