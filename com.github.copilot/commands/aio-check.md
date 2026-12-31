---
description: "Check which Google searches show an AI Overview and which sources it cites"
argument-hint: "<search terms, separated by commas or new lines> [--country us] [--lang en]"
---

Run a Google AI Overview check using the `ai-overview-check` skill from this plugin for: $ARGUMENTS

Treat the argument as a list of Google searches (up to 25 per run; split larger lists into several runs), with optional `--country` (two-letter code) and `--lang` (Google language code). Show the estimated Apify cost, run the Google AI Overview checker as the skill's "How to start an Actor" section says, wait for the run to finish, read the dataset and the SUMMARY record, classify every query as AI Overview shown, no AI Overview or could not be checked, and present the summary line, the per-query table, the source leaderboard and the Apify cost line. Do not run the Reddit monitor unless the user asks for Reddit, and use the skill's Google AI Mode section only when the user asks about AI Mode. If no search terms were given, ask for them.
