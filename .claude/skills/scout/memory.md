---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | home in three languages, product, sector, use-case, success-story, partner, careers, legal pages | curl -sL raw HTML: Webflow, server-rendered, 31 reads; the FAQ answers sit in the raw HTML of each sector and use-case page | none; the case studies are gated by a form |
| 2026-11-30 | company | English and Brazilian homes, English careers, trust centre, founders' profiles, press | Firecrawl scrape (4) and Exa search (7) | none; LinkedIn read as search snippets and data-provider records |
| 2026-11-30 | competitors | Cognigy, Kore.ai and Userbot sites, rival pages, cost benchmarks | curl -sL raw HTML (21), Exa search (10), one Exa fetch of four URLs and one Firecrawl scrape | trust.cognigy.com empty on Exa fetch, rendered by Firecrawl |
| 2026-11-30 | voice | indigo.ai stylesheets, headlines, LinkedIn posts | curl -sL raw HTML (25) and two stylesheets, Firecrawl scrape (2), Exa search (6) | none; no press kit, /brand and /it/press answer 404 |
| 2026-11-30 | audience | case pages, Teamtailor job ads, customers' and partners' pages | curl -sL raw HTML (29), Exa search (4), Firecrawl jobs search (4), one Exa fetch and one Firecrawl scrape | none; the case pages are gated by a form, the Wekiwi and Santander stories answer 404 |
| 2026-11-30 | narrative | claims, awarding bodies, giveaways, Meta and LinkedIn ad libraries | curl (8), Exa search (10); the ad libraries in the operator's Chrome, Playwright held by another chat | none; the giveaway forms load late and their fields are not in the raw HTML |
| 2026-11-30 | audience deep | sector surveys, regulators' texts, union agreements, conference panels | Exa search (15), Exa fetch (1), curl (5), Firecrawl jobs search (5, 0 rows each) | none; Reddit out of reach |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
