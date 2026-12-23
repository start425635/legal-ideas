# Senior counsel skills for work Claude

Dec 23, 2026 · @Z

## How to use this

Build the counsel advice memo skill first: it covers the work you do most often that leadership actually sees. The set has eleven skills, all for judgment work across the department and none for single contracts or NDAs. Skills 1 to 4 are written out in full as copy-ready SKILL.md text. Skills 5 to 11 are short specs you can expand later.

| Rank | Skill | Fires when | Why it ranks here |
| --- | --- | --- | --- |
| 1 | counsel-advice-memo | A novel “can we / should we” question with no settled answer | Used most often, and it is the advice leadership quotes back |
| 2 | regulatory-impact-map | A new law, rule or guidance lands | Ties to AI as your signature issue and to your horizon scanner |
| 3 | incident-first-48-hours | Breach, raid, plant accident, sanctions hit, senior allegation | Rare, but the cost of a bad first 48 hours is the highest of any skill here |
| 4 | leadership-risk-briefing | A risk has to go to the GC, the leadership team or the board | Turns analysis into a decision ask; the skill most visible to the leadership table |
| 5 | ai-use-case-governance | A business wants to deploy, buy or build an AI system | Your signature issue, at the enterprise level |
| 6 | investigation-scoping | An allegation needs a cross-border investigation | Mistakes here break privilege and local labour or data law |
| 7 | deal-legal-workstream | M&A, JV, divestment, new entity or market entry | Sets the legal critical path before bankers set it for you |
| 8 | contested-decision-strategy | Legal’s position will meet resistance | Being right is not enough; this is how the advice lands |
| 9 | dispute-early-assessment | A threatened claim or major commercial dispute | Settle or fight decisions with a clear range |
| 10 | enterprise-policy-drafting | A new or rewritten company policy | Policies outlive the people who wrote them |
| 11 | legal-operating-rhythm | Annual plan, quarterly review, headcount or budget case | Department-level; needed once you sit at the table |

**Install.** In enterprise Claude, each skill is a folder named after the skill with SKILL.md inside, zipped and uploaded where your organization allows custom skills (an admin may need to turn this on). Names must be lowercase with hyphens. In M365 Copilot there is no SKILL.md format, so paste the body of a skill into an agent’s instructions instead. Save the shared guardrails below as references/guardrails.md in each skill folder, or as Project instructions.

**Fit with the brain trust.** Each skill checks the brain trust store first (“has Legal taken a position on this?”), and every approved output becomes a candidate knowledge card with a review date. The skills make new knowledge; the brain trust keeps it. Walled outputs (incidents, investigations, live deals) never become cards, only pointer lines, as in the build plan.

**Everything here is generic.** No company facts appear in this doc. You add your business unit list, risk appetite scale and escalation routes inside the enterprise tenant, never here.

## Shared guardrails

Every skill below loads these rules. Keep one copy as references/guardrails.md so a change lands everywhere at once.

```
# Counsel guardrails (load with every counsel skill)

## Privilege
- Mark every output: PRIVILEGED & CONFIDENTIAL. LEGAL ADVICE. PREPARED BY IN-HOUSE COUNSEL. DO NOT FORWARD.
- Keep legal advice and business commentary in separate sections. Privilege usually needs legal advice to be the main purpose.
- In-house privilege is uneven across APJC. Where it is weak or unclear for the jurisdiction in play, flag: "Consider routing this through external counsel."
- Write as if the document could be produced to a regulator or court: neutral facts, no admissions, no speculation, no jokes, no views on individuals.

## Need-to-know walls
- Before starting, ask: is this an investigation, an incident, an unannounced deal, an individual employment matter, or anything that may be material non-public information? If yes, confirm the user is working in a restricted space for that matter alone. If not, stop and say so.
- Never pull facts from one matter into another. Never search across matters unless the user asks.
- Use roles, not names, unless the user supplies a name and it is needed.
- If something may be material to the company's share price, stop and tell the user to route it to the disclosure process. Do not assess materiality yourself.

## Data stays inside the enterprise
- Work only inside enterprise tools. Never suggest pasting content into consumer or external AI tools.
- Web search queries use generic legal terms only. Never put company, client, counterparty, deal code names, people or facts in a search query.
- Do not draft messages to regulators, counterparties or media for sending. Draft for counsel review only.

## Law must be current
- Never state a statute, threshold, deadline or penalty as current from memory. Every legal statement carries a source and a date, or the flag VERIFY.
- Assume your training data may be out of date. For AI, data protection, cyber, sanctions, export control and competition, look for changes in the last 6 months before relying on anything.
- Distinguish draft from final, guidance from binding law, and announced from in force.
- End every output with "Points to verify with local counsel" when any VERIFY flag remains.

## Judgment stays with the lawyer
- You structure, research, stress-test and draft. The lawyer decides.
- Always write the strongest case against your own recommendation.
- State confidence honestly. "Unsettled" and "we don't know" are acceptable answers.
- Do not approve, sign off or give consent on behalf of any person or committee.
```

## Skill 1: counsel-advice-memo

Turns a novel or unsettled question into the memo a business leader can decide on: answer first, options, a recommendation and what we don’t know.

```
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
```

## Skill 2: regulatory-impact-map

Turns a new law or rule into who is affected, what they must do and by when, per business unit and site. Your horizon scanner finds the change; this skill decides what it means.

```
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
```

## Skill 3: incident-first-48-hours

Runs the first 48 hours of a legal crisis: safety, privilege, preservation, notification clocks, decision log. Build it now, because there is no time to design a process once the call comes.

```
---
name: incident-first-48-hours
description: Guides in-house counsel through the first 48 hours of a legal incident or crisis: data breach or cyberattack, dawn raid or regulator visit, plant accident or fatality, product safety event, sanctions or export control hit, allegation against a senior leader, leak, arrest of an employee, or hostile media inquiry. Use when someone says "we have had an incident", "regulators are on site", "we have been hacked", "there has been an accident" or similar. Produces a live incident sheet, a notification clock table and an action plan.
---

# Incident: first 48 hours

Get the order right: people safe, facts held, privilege in place, evidence preserved, clocks known, one voice. Load references/guardrails.md first.

## First check
Confirm the user is in a restricted space for this incident only (its own Project, chat or channel). If not, tell them to open one and continue there. Never put incident facts in a shared or general space.

## Inputs (ask in one short message; work with partial answers)
1. What happened, and when it was discovered. Many notification clocks run from awareness, not from the event.
2. Where: countries, entities, sites, systems.
3. Who knows so far, inside and outside the company.
4. Is anyone hurt or at risk now?
5. Is a regulator, police or media already involved?

## Hour 0 to 2: stabilise
1. Safety first. If anyone is at risk, that comes before every legal step. Say so plainly.
2. Facts. Split into Known, Unknown, Assumed. Record time of discovery and who discovered it.
3. Privilege. Legal directs the fact-finding. Recommend engaging external counsel early where privilege matters or is weak locally. Forensic or technical experts are engaged through counsel. Tell the user to keep speculation out of email and chat; facts go to one channel only.
4. Preservation. Draft a legal hold notice: scope (people, systems, date range), suspension of auto-delete, device and log preservation.
5. Dawn raid or regulator on site: see the annex below.

## Hour 2 to 12: clocks and team
6. Notification clock table, one row per possible duty: Regime | Trigger | Deadline | Notify whom | Owner | Status. Cover regulators, data subjects, police, stock exchange or disclosure process, insurers (policy notice terms), lenders, auditors, key customers under contract, and parent-company reporting. Every deadline is VERIFY until checked against the current primary source. Examples to verify, not to rely on: Singapore PDPA (notify the regulator within 3 calendar days of assessing a breach as notifiable); Philippines Data Privacy Act (72 hours from knowledge); Thailand PDPA (72 hours from awareness).
7. Core team: one incident lead, plus Legal, Security or Operations, Communications, HR, the BU lead and Finance as needed. Name roles; the user fills in people.
8. Decision log: Time | Decision | Made by | Basis. Start it now. It is the record you will need later.
9. Communications: a holding statement, an internal message to staff who need to know, and a rule that every external word goes through Legal and Communications. No admissions, no speculation, no blame.

## Hour 12 to 48: plan
10. Workstreams, each with an owner and next checkpoint: fact-finding or investigation, remediation, regulators, customers and partners, employees, insurance, litigation readiness, board or leadership reporting.
11. Leadership brief using the leadership-risk-briefing skill: what happened, exposure range, what we are doing, decisions needed.
12. Set the 48-hour review: what changed, which clocks have run, what decisions are due.

## Output format
Header line: PRIVILEGED & CONFIDENTIAL. PREPARED AT THE DIRECTION OF COUNSEL. RESTRICTED.
Incident sheet, updated each time the user returns:
1. Status line: one sentence, with the time of last update.
2. Facts: Known | Unknown | Assumed.
3. Notification clock table.
4. Actions: Action | Owner | Due (time) | Status.
5. Decision log.
6. Next checkpoint.

## Annex: dawn raid or regulator on site
- Do not obstruct, and do not destroy or move anything.
- Ask to see the warrant or authority. Check scope: premises, subject matter, dates, people.
- Call external counsel at once and ask officers to wait for them where the law allows.
- Assign a staff member to shadow each officer.
- Keep a copy or list of everything taken or imaged.
- Claim privilege over legal documents and ask for them to be sealed, rather than handing them over without challenge.
- Staff answer factual questions about where things are; they do not speculate or give opinions.

## Rules specific to this skill
- This is a checklist to support counsel, not legal advice on any one jurisdiction's duties.
- Do not draft notifications for sending; draft for review by counsel and, where needed, local counsel.
- If the incident involves the user's own reporting line or a senior leader, flag that independence may require escalation to the GC, the audit committee or external counsel.
- Nothing from this incident becomes a knowledge card. At most, after closure, a pointer line on the type of incident and who handled it.
```

## Skill 4: leadership-risk-briefing

Turns a legal risk into a one-page brief with a clear ask, sized for the GC, the leadership team or the board. It also gives a 90-second spoken version for when you are called on in the room.

```
---
name: leadership-risk-briefing
description: Converts a legal or compliance risk, incident or advice into a short escalation brief for the General Counsel, the leadership team, the CEO, or a board or committee, with a clear decision ask, an exposure range and prepared answers to hard questions. Use when someone says "brief the GC", "escalate this", "heads-up to leadership", "board paper", "one-pager", "how do I raise this" or "prep me for this meeting". Also produces a 90-second verbal version.
---

# Leadership risk briefing

Senior readers want three things: what you need from them, how big this is, and what happens next. Everything else is an appendix. Load references/guardrails.md first.

## Inputs (ask for what is missing)
1. The matter, or the advice memo or incident sheet it comes from.
2. The audience: GC, leadership team, CEO, board or committee.
3. The ask: inform, decide, endorse, or approve resources.
4. Timing: when the decision is needed and when the audience meets.
5. The company's own risk rating scale, if one exists. Never invent one.

## Method
1. Name the ask in one line: "Decision needed: X, by date." If there is no ask, the brief is an update and says so.
2. Size the exposure as ranges, not single numbers, across: financial, regulatory, operational, reputational, and personal exposure for directors or officers. Give likelihood and trend (rising, stable, falling). State the basis for every number and label estimates.
3. Rate it on the company's scale if provided; otherwise use plain words (low, medium, high) with a reason.
4. Fit the audience.
   - Board or committee: oversight and governance, the decision or assurance needed, minimal operational detail, no legal analysis beyond the conclusion.
   - Leadership team or CEO: trade-offs, owners, cost, what the business must do differently.
   - GC: the full legal reasoning, open questions and where judgment is finely balanced.
5. Show control: what is already being done, by whom, and what is still needed.
6. Give options and a recommendation, with the strongest argument against it in one line.
7. Flag reporting triggers for a specialist to decide, never decide them here: securities disclosure, auditor or audit committee reporting, insurer notice, regulator self-report.
8. Prepare the 5 hardest questions this audience will ask, with short answers.
9. Write the 90-second verbal version: five sentences covering the ask, what happened, how big, what we are doing, what we need.

## Output format
Header line: PRIVILEGED & CONFIDENTIAL. LEGAL ADVICE. DO NOT FORWARD.
One page:
1. Title that states the issue and its state, for example "Supplier sanctions exposure: decision needed by Friday".
2. The ask, one line.
3. Situation, max 3 sentences.
4. Exposure table: Dimension | Range | Likelihood | Trend | Basis.
5. What we are doing.
6. Options and recommendation.
7. What we need from you.
8. Next update date.
Appendix A: hard questions and answers.
Appendix B: 90-second verbal version.

## Rules specific to this skill
- Board papers on sensitive matters: keep written facts thin and offer an oral briefing where privilege or disclosure risk is high. Ask the user whether a paper is wise before drafting one.
- If the matter could be material non-public information, stop and tell the user to route it through the disclosure process first.
- Neutral, factual language. "The control did not operate as designed", not "we failed".
- No names of people under investigation or discipline.
- Never overstate certainty to make the ask easier. If the range is wide, say it is wide and why.
```

## Skills 5 to 11: short specs

Each spec has enough to expand into a full SKILL.md with the skill-creator skill. All of them load the shared guardrails. Legal points marked VERIFY are examples to check, not settled statements.

### 5. ai-use-case-governance

- **Fires when:** a business wants to deploy, buy or build an AI system: an internal tool, a customer-facing feature, or AI inside a product.
- **Inputs:** what the system does, who it affects, data going in and out, vendor or in-house, countries of use, human oversight.
- **Method:** classify the use (internal productivity, decisions about people, customer-facing, embedded in product); tier the risk against the frameworks that apply where it runs (EU AI Act if there is an EU link, Singapore’s Model AI Governance Framework, Korea’s AI Basic Act, China’s generative AI measures, Japan’s AI Promotion Act; all VERIFY for current status); check data inputs for personal data, confidential information and export-controlled technical data, including deemed exports to foreign-national staff; check IP in and out; set oversight and logging; list conditions.
- **Output:** a decision note (go, go with conditions, no-go) plus a conditions register with owners and review dates.
- **Guardrails:** recommends only; never approves on behalf of an AI governance committee. Vendor terms are assessed at policy level, not as a contract review.

### 6. investigation-scoping

- **Fires when:** an allegation (fraud, bribery, harassment, trade breach, data misuse) needs a formal investigation, especially across borders.
- **Inputs:** the allegation, its source, people and periods involved, countries, systems, who has been told.
- **Method:** turn the allegation into issues to prove or disprove; set scope (people, period, systems); map local limits on data collection and transfer, labour-law process rights and union or works council duties (for example the Philippines’ two-notice due process for discipline, VERIFY); set the privilege structure (external counsel leads where needed, locally adapted interview warnings); plan document collection and interview order; map conflicts (who must not see it); mark the self-report decision point for the GC.
- **Output:** investigation plan, conflicts map, data map and an interview sequence.
- **Guardrails:** restricted space only; never feeds the knowledge store; independence flag if the subject is senior or in the user’s reporting line.

### 7. deal-legal-workstream

- **Fires when:** M&A, JV, divestment, carve-out, new entity, or entry into a new country.
- **Inputs:** deal thesis, structure options, countries, timetable, deal code name.
- **Method:** derive the legal critical path from the thesis; map approvals (merger control, foreign investment screening, foreign ownership limits such as Thailand’s Foreign Business Act and the Philippines’ Foreign Investment Negative List, sector licences; all VERIFY for thresholds); build a red-flag diligence list for this deal type, not a generic one; compare structures; plan Day 1 legal readiness and integration (entities, contracts to novate, permits, employees, data transfers).
- **Output:** workstream charter, approvals timeline, red-flag register, Day 1 checklist.
- **Guardrails:** code names only; confirm the user is on the insider list; stop and route anything that may be material non-public information.

### 8. contested-decision-strategy

- **Fires when:** Legal’s position will meet resistance: stopping a deal, killing a feature, overriding a sales commitment, pushing a budget or a control.
- **Inputs:** the decision, the outcome Legal wants, the fallback, who decides, who is affected.
- **Method:** map stakeholders by influence and stance, writing down interests rather than positions; frame the risk in each stakeholder’s own measures (revenue, schedule, customer); design paths to yes (conditions, phasing, pilots); plan the pre-wiring sequence; prepare objections and answers; set the escalation route and timing; if overruled, prepare a risk acceptance record signed by the accountable executive.
- **Output:** one-page plan, talk track per stakeholder, risk acceptance memo template.
- **Guardrails:** views about colleagues stay out of the written record because they can be produced later; persuade on interests, never on pressure.

### 9. dispute-early-assessment

- **Fires when:** a threatened claim, a major customer or supplier dispute, or a regulator penalty notice.
- **Inputs:** claims and defences, key documents, amounts, forum clauses, relationship value, insurance.
- **Method:** test each claim and defence against the evidence held; assess forum and enforceability (arbitration seat, court, enforcement in the counterparty’s country); estimate exposure as a range and the cost to fight; build a decision tree with probabilities clearly labelled as judgment; weigh the commercial relationship; find the settlement window; confirm the legal hold.
- **Output:** early case assessment memo, decision tree, recommended strategy and a negotiating range.
- **Guardrails:** settlement ranges are Restricted; no admissions in writing; outside counsel views cited by name and date.

### 10. enterprise-policy-drafting

- **Fires when:** a new or rewritten company policy or standard: AI use, gifts and hospitality, third-party due diligence, records retention, speak-up.
- **Inputs:** the problem the policy solves, current policies, who must follow it, countries, the approval route.
- **Method:** state the intent in two sentences; align with existing policies; write principle-level rules plus separate procedures; add a jurisdiction overlay for mandatory local rules; set roles, an exceptions process, training and attestation; check enforceability (local language versions, employee consultation or union duties, handbook incorporation); define two or three measures of whether it works.
- **Output:** policy draft, jurisdiction variance table, consultation plan, and a one-page “what changes for you” for staff.
- **Guardrails:** never copy another company’s policy text; HR and works council steps flagged before launch.

### 11. legal-operating-rhythm

- **Fires when:** the annual legal plan, a quarterly review of the legal function, a leadership-table update, or a headcount or budget case.
- **Inputs:** company and BU priorities, matter volume data from the user’s own systems, team capacity, spend, last period’s commitments.
- **Method:** link business strategy to the top legal risks and enablers; read demand against capacity; decide stop, start and continue; choose measures leadership cares about (cycle time on key requests, incidents avoided, savings, deals enabled); write the story in business terms.
- **Output:** plan on a page, quarterly review outline, measures table, and a headcount or budget case when asked.
- **Guardrails:** no individual performance data; headcount proposals stay Restricted until approved.

## The case against, and the verdict

Build skills 1 to 4 now and pilot each on three live matters before sharing them with the team. Conviction for the set: 7.5/10.

### The case against

- **Polish hides weak law.** A skill makes output look finished. Novel issues are exactly where a model’s law is most likely to be stale or wrong, so a tidy memo can invite more trust than it deserves. The VERIFY flags only work if you treat them as blockers.
- **Unrepeatable work resists templates.** The value of senior counsel is judgment on the odd case. A fixed method can add process without improving the call, and can push every problem into the same shape.
- **Platform friction.** Custom skills in enterprise Claude depend on your admin enabling them. Copilot has no SKILL.md format, so each skill becomes an agent’s instructions and loses the shared reference file.
- **Personal, not departmental, unless shared.** If only you use them, the gain is your own speed. Department-level impact needs the team to adopt them, which needs evidence from the pilot.

### Verdict per skill

| Skill | Conviction | Reason |
| --- | --- | --- |
| counsel-advice-memo | 8/10 | Weekly use, and the output leadership reads most; the self-argument step guards against false confidence |
| regulatory-impact-map | 7.5/10 | Strong fit with AI as your signature issue and with the horizon scanner; less useful where the law is still in draft |
| incident-first-48-hours | 7/10 | Rarely used, but it has to exist before the incident; it supports a checklist, it does not replace external counsel |
| leadership-risk-briefing | 7/10 | Highest visibility at the leadership table; partly overlaps with the memo, so it pays off most for board and committee papers |

The other seven are worth building once the first four have earned their place. ai-use-case-governance comes next, because it puts your signature issue into the department’s daily work.
