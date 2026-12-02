---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://indigo.ai/it/ · 05-projects/complete-your-brain/history.md -->

**An account is out when its contact volume is too small to need agents, when it wants a self-serve tool with a monthly price, or when it sells conversational AI itself.** [HYPOTHESIS] The account that passes every row and should still not be worked is the one that wants a chatbot on its site by next week: it is buying a widget, and the project indigo.ai sells will look slow and expensive to it.

## General exclusions

<!-- source: https://indigo.ai/it/ · https://digitalrunner.it/confronti/chatbot-ai/ · https://guide.indigo.ai/tech-deep-dives/product-architecture -->
| Exclusion | Fails when |
|---|---|
| Too few contacts | [HYPOTHESIS] fewer than about 1,000 customer conversations a month on every channel together |
| No customer service function | nobody owns customer care or the contact centre: a small shop or a sole trader |
| A self-serve buyer | the account asks for a price list and a free trial and will not take a demo or a project |
| A competitor | the account sells conversational AI, a contact centre platform or contact centre outsourcing |
| Data that may not leave its own servers | [HYPOTHESIS] the security policy allows only an on-premises installation, while the platform runs in EU cloud data centres |

## First-level requests at volume exclusions

<!-- source: https://indigo.ai/it/casi-duso/assistenza-clienti -->
| Exclusion | Fails when | The question that settles it |
|---|---|---|
| No repeated requests | [HYPOTHESIS] every request is a different case that needs a specialist | "Of last month's requests, how many were the same ten questions?" |
| Customer care outsourced and locked | the outsourcing contract covers the digital channels for years | "Who answers your chats today, and until when is that contract signed?" |
| No digital channel | every contact arrives by phone | "How many of your contacts arrive by chat, WhatsApp or email?" |

## The phone line still run by people exclusions

<!-- source: https://indigo.ai/it/prodotto/agenti-ai-voce -->
| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Telephony locked by a third party | [HYPOTHESIS] the outsourcer owns the phone platform and the line cannot be integrated | "Who owns your phone platform and your IVR?" |
| Calls that are all complex | [HYPOTHESIS] every call needs advice a regulator reserves to a person | "Which calls could a caller close without speaking to an advisor?" |
| Too few calls | the line takes a few dozen calls a day | "How many calls does the line take in a normal week and in a peak week?" |

## Leads and a network waiting for an answer exclusions

<!-- source: https://indigo.ai/it/casi-duso/supporto-vendite -->
| Exclusion | Fails when | The question that settles it |
|---|---|---|
| No lead flow and no network | the company sells only face to face, with no inbound requests and no dealers | "Where do your leads come from, and how many a month?" |
| No consent for outbound | the lead lists carry no consent for calls or messages | "Do your leads consent to be called back or messaged?" |
| The network will not use a new channel | [HYPOTHESIS] dealers or agents refuse anything beyond their own sales rep | "How do your dealers ask you for information today?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
