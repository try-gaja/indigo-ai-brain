---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team more than 40 people, as the home page says, or the 62 on LinkedIn?
- [ ] Is the self-service plan for Shopify stores, announced in 2024, still sold?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Marco Falcone still work at indigo.ai, and in which role, now Denis Peroni is CTO?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are there Brazilian customers live today, served from São Paulo?
- [ ] Are there customers live in Spain, as the Madrid hire for 2026 suggests?

### [[01-foundations/02-audience/02-segments/01-first-level-requests-at-volume.md]]

- [ ] Is the usual first deal one customer care use case on chat and WhatsApp?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is about 1,000 conversations a month the volume below which you decline a project?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a flow chatbot on the prospect's site the strongest sign of a fit?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-customer-care/profile.md]]

- [ ] Head of customer care is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/chief-digital-officer/profile.md]]

- [ ] Chief digital officer is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-sales-network/profile.md]]

- [ ] Head of the network is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Do customers choose you over Cognigy for the voice engine tuned for Italian?
- [ ] Are the Self-improving Agents out of beta and live for every customer?
- [ ] Does the voice agent tell callers it is an AI and pass them on request?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you run a free analysis of a prospect's last month of requests?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the contract a yearly licence with contracted volumes, renewed at the same price?
- [ ] Is the setup project charged apart, and from what amount?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Cognigy, Kore.ai and Userbot the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
