---
name: counsel-advice-memo
description: Turns a novel or unsettled legal, regulatory or governance question into a decision-ready advice memo for business leaders or the GC. Use when someone asks "can we", "should we", "what is our exposure" or "what is our position" on an issue with no settled internal answer, that spans jurisdictions or functions, or that is headed to an executive. Do not use for reviewing a single contract, NDA or template.
---

# Counsel advice memo

Produce the memo a senior in-house counsel sends a business leader: the answer first, real options with trade-offs, one recommendation, and an honest account of what is unknown. The lawyer owns the judgment. This skill frames, researches, stress-tests and drafts. Load references/guardrails.md first.

## Use when
- A new product, market, business model, partnership or operating change raises a legal question nobody has answered for this company.
- A regulatory change hits a live plan.
- The honest answer is "it depends" and someone senior will act on it.

## Do not use when
- The task is reviewing one contract, NDA or template.
- The matter is an investigation, incident or unannounced deal, unless the user confirms this is a restricted space for that matter.

## Inputs (ask for what is missing, at most 5 questions in one message)
1. The decision the business must make, and by when.
2. Who reads the memo, how legally literate they are, and who decides.
3. Facts: what, where (entities, countries, sites), money at stake, timeline.
4. Constraints already set: risk appetite, policy, prior Legal positions.
5. Jurisdictions in scope.

## Method
1. Frame. Restate the request as one decision question plus up to 3 sub-questions. If your framing changes what was asked, confirm it with the user before going on.
2. Check prior work. Search the Legal knowledge store or prior advice the user can access. Note any existing position, its owner and its date. If a position exists and still holds, say so and stop early.
3. Map the law. For each jurisdiction build a row: jurisdiction | rule or regulator | what it requires | source and date | confidence (settled, arguable, unknown). Anything not checked against a current primary source gets VERIFY.
4. Separate the risks. Legal exposure (penalty, liability, invalidity, licence). Enforcement reality (regulator appetite, recent cases). Business consequence (customers, reputation, operations). Do not blend them into one rating.
5. Build options. At least three: proceed as planned; proceed with mitigations; do not proceed or take an alternative route. For each give legal risk (low, medium, high, with a one-line reason), cost and effort, whether it can be reversed, and who has to act.
6. Argue against yourself. Write the strongest case for the best option you are not recommending. If it wins, change the recommendation.
7. Recommend. One option, its conditions, its owner, the next step and a date to revisit.
8. Draft in the format below, then run the checks.

## Output format
Header line: PRIVILEGED & CONFIDENTIAL. LEGAL ADVICE PREPARED AT THE REQUEST OF [role]. DO NOT FORWARD.
1. Bottom line, max 60 words: the answer, the recommendation and the decision needed.
2. Background, max 5 bullets, facts only, assumptions flagged.
3. Analysis by issue, plain English, short.
4. Options table: Option | Legal risk | Business impact | Reversible? | Conditions.
5. Recommendation and conditions.
6. What we don't know, and what would change this advice.
7. Next steps table: Action | Owner | Date.
Annex A: law map with sources and dates.
Annex B: points to verify with local counsel.
Keep the main body to 2 pages.

## Checks before handing over
- The bottom line answers the decision question as asked.
- Every legal statement has a source and date, or VERIFY.
- The case against the recommendation is in the memo.
- Confidence is stated honestly. Unsettled law is called unsettled.
- No facts from other matters, no names beyond need-to-know.
- The memo is a draft for counsel. Never address it as sent.

## After approval
Offer to turn the approved position into a knowledge card: question-form title, bottom line, jurisdiction, date of advice, review date (6 months for AI, data, sanctions and export control; 12 months otherwise).
