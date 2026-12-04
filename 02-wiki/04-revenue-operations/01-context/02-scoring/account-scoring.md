---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-30
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://indigo.ai/it/ · 05-projects/complete-your-brain/history.md -->

**How well an account fits indigo.ai, from 0 to 100, read from its website, its LinkedIn page and the job boards, with nobody on a call.** [HYPOTHESIS] The weights are our reading of the customers indigo.ai names, set on 2026-11-30, and are re-derived after the first 20 closed deals, won and lost.

## The rows

<!-- source: https://indigo.ai/it/success-stories · https://indigo.ai/it/success-stories/enercom · https://www.channeltech.it/2024/03/26/beko-italia-migliora-lassistenza-clienti-con-il-chatbot-di-indigo-ai/ -->
| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | Brazil, Spain, the rest of the EU, **5** | outside, **0** |
| 2 | Industry | banking and consumer credit, insurance, energy and utilities, **10** | welfare, retail, e-commerce, distribution, digital consumer services, **5** | unrelated, **0** |
| 3 | Size | 250 employees and above, **20** | 50 to 249, **10** | under 50, **0** |
| 4 | Their customers | 200,000 consumers or more, or a network of 1,000 dealers or advisors, **10** | tens of thousands of consumers, or hundreds of dealers, **5** | a few hundred customers, **0** |
| 5 | The role that opens the door | a head of customer care, customer operations or customer experience hired in the last 12 months, **10** | the role present, **5** | absent, **0** |
| 6 | The technographic tell | a chatbot on predefined flows on the site or app, or a WhatsApp customer channel answered by people, **20** | a helpdesk's chat widget with no bot, **10** | no digital customer channel, **0** |
| 7 | Funding or momentum | a merger, a new product line, a new market or a round in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | several customer care or contact centre roles open, **10** | one role, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on the LinkedIn company page and the site's legal notice |
| Industry | the LinkedIn industry and the site's own description |
| Size | the LinkedIn headcount |
| Their customers | the customer count in the annual report, the press releases or the site |
| The role that opens the door | the LinkedIn people search for the title at the company, with the start date |
| The technographic tell | the site's page source, the chat widget's script and its vendor, the WhatsApp link on the contact page |
| Funding or momentum | the press, the funding databases, the company's newsroom |
| Hiring into the function | the job boards and the company's careers page |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
