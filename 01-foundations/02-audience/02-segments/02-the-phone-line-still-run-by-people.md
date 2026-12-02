---
status: emergent
scope: company
description: "Segment B: the phone line still run by people"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Segment B: The phone line still run by people (tens of thousands of calls a month)

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://indigo.ai/it/prodotto/agenti-ai-voce · 05-projects/complete-your-brain/history.md -->

**The phone line still run by people: insurers, banks and utilities whose customers still call, tens of thousands of times a month, through an IVR menu to an operator, internal or outsourced.** The large energy sellers took 48.7 million calls in 2024 and banks 52.6 million inbound calls. In insurance the phone is where 80% of the relationship runs, between the customer and the agent, in the words of an insurer's marketing lead.

## Segment at a glance

<!-- weight: 0.9 | source: https://www.arera.it/fileadmin/allegati/relaz_ann/25/VOLUME_1_definitivo.pdf · https://www.abi.it/abi-persone-e-tecnologie-guidano-levoluzione-dei-contact-center/ -->
| Item | Value |
|---|---|
| Revenue | [HYPOTHESIS] above 100M EUR, the size of a company that runs its own contact centre |
| Employees | 500 and above, with a contact centre of dozens to hundreds of operators |
| Funding | established companies and groups; the outsourcing contract and its renewal date shape the approach |
| Team it serves | the contact centre, internal or outsourced, and the claims or complaints office behind it |
| Typical stack | a contact centre platform such as Genesys or AWS Connect, an IVR, a CRM, the claims, billing or core system |

## Pain points

<!-- source: https://indigo.ai/it/settori/insurance · https://www.arera.it/fileadmin/allegati/docs/25/399-2025-R-com.pdf · https://www.insurancereview.it/insurance/contenuti/convegni/2999/compagnie-agenti-clienti-non-sbagliare-nell-ultimo-miglio · https://www.cmimagazine.it/30896-un-voice-bot-per-il-servizio-idrico-lesperienza-di-ciip/ -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| The line at the peak | "Ogni richiesta è urgente. Ma gestirle tutte, ogni giorno, non è sostenibile", in indigo.ai's words | the operator hours and the outsourcer's invoice of every peak | [HYPOTHESIS] the line is staffed for the peak and paid for all year |
| The standard with a sanction | ARERA asks an average wait of at most 180 seconds and a service level of at least 85%, every month | two semesters off the standard can open a sanction proceeding | the regulator measures the wait to a person, so a bot that hides it does not count |
| The menu callers skip | ARERA allows at most two choices before an operator | callers press through to a person for a question a machine could close | [HYPOTHESIS] the IVR routes calls and closes none |
| A bot that answers badly | "Dare al cliente un'informazione parziale o imprecisa è controproducente: genera confusione e sfiducia, peggio del silenzio", a water utility's contact centre lead | a failed first voice bot and a team that will not try again | the first voice bots were built on scattered information and answered when they should have passed the call |

## Goals

<!-- weight: 0.9 | source: https://www.arera.it/fileadmin/allegati/docs/25/399-2025-R-com-ALLEGATO_A.pdf · https://www.ivass.it/media/comunicati/documenti/2026/ivcs819.pdf · https://www.abi.it/abi-persone-e-tecnologie-guidano-levoluzione-dei-contact-center/ -->
| Goal | How they measure it |
|---|---|
| Hold the regulator's standard | in utilities, the average wait of at most 180 seconds and the service level of at least 85%, in five months out of six |
| Resolve at the first call | first-contact resolution, 78% on calls in banks |
| Answer complaints in time | 45 days for insurers under IVASS regulation 24, 30 for energy sellers under ARERA |
| Hours freed | operator hours per year, as the 1,600 of the insurance voice case |

## Value proposition

**[HYPOTHESIS] Your customer line answers every call at once, in Italian, closes the calls that need no person and passes the rest to an operator with the context, inside the contact centre you already run.** It leads here because the phone holds most of this segment's cost, and no other offer of the company reaches it.

## Current alternatives

<!-- source: https://www.covisian.com/it/ · https://www.slc-cgil.it/images/20250310-konecta_Accordo_Agent_Assist_del_10.03.2025.pdf -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | operators behind an IVR menu, more at the peak | [HYPOTHESIS] the calls that close alone leave the queue, and the operators take the rest with the context |
| Do it yourself | a voice bot built with the contact centre platform's own tools, or a pilot that stopped at the proof of concept | a voice engine tuned for Italian, with 83% of 1,200 insurance calls closed in a month |
| Allocate budget | the outsourcer's own AI, as Covisian's AI supervised by a person or Konecta's Agent Assist; Cognigy inside the contact centre suite | one supplier for the phone and the chat, inside the line the company owns |

## Barriers

- **The phone platform belongs to someone else.** The outsourcer or the telecom team owns the line and the IVR.
- **The rules on voice assistants.** ARERA's resolution 399/2025 asks a warning before the assistant answers and an operator on request, and the AI Act asks the disclosure from the first word.
- **The unions.** Three contact centre agreements of 2025 and 2026 set what an AI may record about operators, and one struck out sentiment analysis.
- **The customers.** A water utility expects "non grandi numeri" from callers with a high average age.

## Buying process

| Item | Value |
|---|---|
| Who signs | the COO, on the contact centre or claims manager's case |
| Budget | the operations budget against the outsourcing contract, through procurement and, in a bank or insurer, the ICT supplier register |
| Sales cycle | [HYPOTHESIS] four to nine months: the line, the IVR and the contact centre platform are integrated and tested first |
| Way in | the contact centre manager, before the outsourcing contract renews or after a peak that broke the standard |
| Owner after the signature | the contact centre manager, with IT |

## Channels

- **A call to their own line.** The voice wedge: an agent on their FAQ they can call.
- **The insurance voice case.** 1,200 calls in a month, its COO quoted.
- **Insurance and utility events.** The conferences where claims and customer experience heads speak.
- **The contact centre platform's partners.** The integrators who run the account's Genesys or AWS Connect.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
