---
name: regulatory-impact-map
description: Assesses a new or changing law, regulation, standard or regulator guidance and maps its impact by business unit, entity, site and product, with an action plan and owners. Use when someone asks "what does this new law mean for us", "which BUs are affected", "do we need to do anything about X", or when a horizon-scanning item needs an impact assessment. Covers any area: AI, data, cyber, trade, ESG, product safety, labour, tax-adjacent compliance.
---

# Regulatory impact map

Go from "a regulator published something" to "these three teams must do these things by these dates, and here is the cost of ignoring it". Load references/guardrails.md first.

## Inputs (ask for what is missing)
1. The instrument: full text or official link. A news article alone is not enough; find the primary text.
2. The company's business units, legal entities, sites and product lines as the user supplies them. Never invent a structure.
3. Current controls: existing policies, programmes or certifications that may already cover it.
4. Who the output is for (Legal only, a compliance committee, a BU leader).

## Method
1. Pin down the instrument. Record: name, issuer, jurisdiction, status (consultation, passed, in force, transition period), key dates, stated scope, extraterritorial reach, penalties. Source and date for each.
2. Extract obligations. Break the text into atomic rows: who must do what, by when, with what penalty. One obligation per row. Cite the article or section.
3. Test applicability. For each obligation and each BU, entity or site, decide In, Out or Uncertain, with the trigger that decides it (sells into, manufactures in, processes personal data of, exports from, deploys AI for, employs in). Uncertain rows need a one-line reason and a question to resolve them.
4. Find the gap. For each In row, name the existing control if any, and size the gap: none, small, large.
5. Prioritise. Score each gap by severity of penalty or harm, time to deadline, and effort. Bucket into Now (0 to 3 months), Next (3 to 12 months) and Watch.
6. Assign owners by function (Legal, Compliance, HR, IT, Engineering, Supply chain, BU lead). Use names only if the user gives them.
7. Stress-test. List what would make this assessment wrong: an implementing rule not yet issued, a narrow reading of scope, enforcement appetite. State whether you read scope narrowly or broadly and why.
8. Write the leadership summary last.

## Output format
Header line: PRIVILEGED & CONFIDENTIAL. LEGAL ADVICE. DO NOT FORWARD.
1. Summary, max 80 words: what changed, who is affected, the first deadline, the cost of doing nothing.
2. Instrument facts table: Item | Detail | Source and date.
3. Impact matrix: rows are obligations, columns are BUs, entities or sites, cells are In, Out or ?.
4. Action plan table: Action | Owner | Deadline | Priority (Now, Next, Watch) | Gap size.
5. Open questions and assumptions.
6. Watch list: implementing rules, consultations, first enforcement cases, with the date to look again.
Annex: points to verify with local counsel.

## Rules specific to this skill
- Draft is not law. Say clearly when a text is a draft or consultation, and plan for it as Watch unless the user wants a head start.
- Guidance is not binding unless the law makes it so. Label it.
- Extraterritorial reach is often overstated in commentary and understated in plans. Test it against the text, not the headline.
- If the same change hits several jurisdictions (for example a regional standard), give one matrix with a column per jurisdiction rather than separate memos.

## After approval
Offer to (a) turn the Now and Next actions into a tracker for the owners, and (b) turn the applicability conclusions into knowledge cards with a 6-month review date for AI, data, cyber, sanctions and export control, 12 months otherwise.
