# Legal brain trust: end-to-end build plan

Dec 22, 2026 · @Z

## Summary

Build the brain trust as a restricted SharePoint list, one row per knowledge card, filled by a five-prompt harvest in the work AI and gated by human review. Each lawyer harvests their own last 24 months, reviews the drafts in one or two sittings, and publishes only what they approve. The work AI is then pointed at that list alone, so “has this been done before?” and “who knows X?” are answered from vetted cards, never from raw mailboxes.

Three rules hold the design together:

- The AI drafts, the lawyer decides, and the list is the only thing anyone else sees.
- Walled matters (investigations, insider and disclosure matters, individual HR matters) never become cards. At most they appear as a pointer: “Z has handled matters of this type, ask him.”
- Every card carries a review date, and a quarterly delta harvest keeps the store current.

Start with yourself as the pilot, then three volunteers, then the department in waves. A personal GitHub repo as a source was set aside: company knowledge stays in company systems.

## Harvest: method and prompt sequence

Run the harvest in quarter-sized windows, eight windows for two years, so each pass fits the tool’s retrieval and output limits. Budget about 20 minutes of AI time and 20 minutes of your review per quarter, roughly five to six hours in total for two years, spread over a few weeks of lunch slots rather than weekends.

The sequence is: rules, inventory, cluster, draft cards, screen, self-review, then your review. Nothing goes into the store until you have marked it Approved.

**Copilot vs enterprise Claude.** In M365 Copilot (Work IQ), the prompts ground on mail, Teams chats, meeting transcripts and files you can already open, so quarter windows by date work well; use a Notebook or Page to keep each quarter’s output, and use the Researcher agent for step 1 if your tenant has it. In enterprise Claude, the prompts work only as far as IT has enabled the Microsoft 365 connector; put Prompt 0 in a Project’s instructions so every pass inherits it. Check with IT which sources each tool can reach (shared mailboxes, Teams channels, the legal DMS) before you start.

### Prompt 0: rules (paste first, or save as agent or Project instructions)

```
You are helping me, an in-house lawyer, build knowledge cards from my own past legal work. The cards will be read only by members of the Legal department.

HARD EXCLUSIONS. Never draft a card for, and never quote from, anything that touches:
1. Internal or regulatory investigations, whistleblower or ethics-line matters, audits of individual conduct.
2. Insider information, securities disclosure, trading windows, earnings, or any matter flagged MNPI.
3. Individual employment matters: named employees, performance, discipline, terminations, grievances, medical or leave.
4. Unannounced M&A, JV or divestment work, and anything under a deal code name that is not yet public.
5. Voluntary disclosures or self-reports to any regulator (export control, sanctions, customs, anti-corruption).
6. Active litigation strategy, settlement positions, or anything marked "restricted", "embargoed" or "legal hold".
7. Board or committee papers.
For items in 1 to 7, output only a POINTER line: practice area, jurisdiction, year, and "Ask [my name]". No parties, no facts, no outcome.

OTHER RULES
- No personal data about non-lawyers. Use roles ("Thailand plant HR lead"), never names. Outside counsel firm and lead partner may be named.
- Summarise in your own words. Never paste text from source emails or documents.
- Point to the source by location (mailbox folder, Teams chat name, file path), not by quoting it.
- If you are unsure whether something is excluded, treat it as excluded and flag it.
- Never invent a position. If the sources do not show a clear conclusion, mark the card "No settled view".
- Mark every output: PRIVILEGED AND CONFIDENTIAL. LEGAL ADVICE. LEGAL DEPARTMENT ONLY.
```

### Prompt 1: inventory one quarter

```
Apply the rules above. Look through my email (sent and received), Teams chats and channels, meeting notes and transcripts, and files I authored or edited, from [START DATE] to [END DATE].

List every distinct legal matter or question I worked on. Output a table with these columns:
Matter label (short, your words) | Date range | Business unit or function | Jurisdiction(s) | Counterparty type (customer, distributor, supplier, regulator, internal) | My role (advised, negotiated, reviewed, escalated) | Outside counsel firm (if any) | Main sources (locations) | Exclusion flag (none, or rule number 1-7)

Include small matters. Merge duplicate threads about the same matter. Do not draft advice yet. At the end, list any sources you could not access.
```

### Prompt 2: cluster into reusable issues

```
Take the inventory table. Group the non-excluded matters into recurring legal issues: the question someone else in Legal would ask again (for example "Can we accept uncapped IP indemnity from a Japanese distributor?").

For each issue give: Issue title phrased as a question | Matters it covers | Jurisdiction(s) | Practice area | Whether my position was consistent across matters (yes, no, evolved).

Keep one-off matters as their own issue only if the answer would help someone else. Drop pure admin. Keep the pointer lines for excluded matters as a separate list.
```

### Prompt 3: draft cards

```
For each issue, draft one card using exactly this schema. One card per issue. Leave a field blank rather than guess.

TITLE: (question form, max 15 words)
PRACTICE AREA: (one from: Commercial; Technology and IP; Data protection; AI and emerging tech; Trade compliance; Anti-corruption and third parties; Competition; Corporate and entities; M&A and JVs; Employment policy; Disputes; Real estate and facilities; Regulatory and licensing; Other)
MATTER TYPE: (Advice; Contract negotiation; Policy or template; Regulatory engagement; Transaction; Dispute; Training)
JURISDICTION: (ISO country codes, or APJC-wide)
BUSINESS UNIT: (as named in the sources)
DATE OF ADVICE: (month and year of the latest position)
BOTTOM LINE: (one sentence, max 40 words, the position a colleague can act on)
WHY: (max 3 bullets)
LIMITS: (when this does not apply, max 2 bullets)
CONFIDENCE: (Settled position; Judgment call; One-off)
INTERNAL OWNER: [my name]
OUTSIDE COUNSEL: (firm, lead partner, or none)
SOURCES: (locations only)
RELATED ISSUES: (titles of other cards)
SUGGESTED REVIEW DATE: (12 months after date of advice; 6 months for data protection, AI, sanctions and export control)
SENSITIVITY: (Standard, or Restricted with the reason)
```

### Prompt 4: screen for walls and sensitive content

```
Re-read every card you drafted against the hard exclusions and other rules. For each card answer: Does it name a non-lawyer? Does it reveal a matter in exclusions 1-7, even indirectly (a date plus a site plus an outcome can identify an investigation)? Does it quote a source? Does it disclose a client's or counterparty's confidential terms beyond what the bottom line needs?

Output: Card title | Pass or Fail | Problem | Fixed version (or "Remove").
```

### Prompt 5: self-review before I look

```
For each card that passed, check the bottom line against the sources you cited. Mark each card: Supported (sources clearly show this position); Partly supported (say what is missing); Not supported (remove). Then flag any cards where my position changed over time, any that rely on law that may have changed since the date of advice, and any two cards that contradict each other. Output the final card set as a table I can paste into Excel, one row per card, one column per schema field.
```

### Your review (the gate)

Go through the table in one sitting per quarter. Each card gets Approve, Edit or Reject, and nothing else. Aim for about two minutes a card. Check three things only: the bottom line is right, the walls held, and the review date is sensible. Then import the approved rows into the store (section on storage below).

## Card template and taxonomy

Each card is one row in the store, and every field below is a column. Choice columns stay closed lists so filters and the AI both work; free text is kept to the bottom line, the reasons and the limits.

| Column | Type | Rule |
| --- | --- | --- |
| Card ID | Text | Owner initials, year, number (ZL-2026-014) |
| Title | Text | A question someone would ask, max 15 words |
| Practice area | Choice | Closed list below |
| Matter type | Choice | Advice, Contract negotiation, Policy or template, Regulatory engagement, Transaction, Dispute, Training |
| Jurisdiction | Multi-choice | ISO codes plus APJC-wide |
| Business unit | Choice | ADI’s own BU and function list, taken from HR or finance, never invented |
| Date of advice | Date | Month of the latest position |
| Bottom line | Text | One sentence, max 40 words |
| Why / Limits | Multi-line | Max 3 and 2 bullets |
| Confidence | Choice | Settled position, Judgment call, One-off |
| Internal owner | Person | The lawyer who answers questions on it |
| Outside counsel | Lookup | A separate list of firms and partners, so spend and relationships roll up |
| Source pointer | Text | Location only, never pasted content |
| Related cards | Lookup | Other Card IDs |
| Sensitivity | Choice | Standard, Restricted, Pointer-only |
| Review by | Date | 12 months after advice; 6 for data, AI, sanctions, export control |
| Status | Choice | Draft, Approved, Needs review, Retired |

**Practice areas (closed list):** Commercial; Technology and IP; Data protection; AI and emerging tech; Trade compliance; Anti-corruption and third parties; Competition; Corporate and entities; M&A and JVs; Employment policy; Disputes; Real estate and facilities; Regulatory and licensing; Other. Review “Other” each quarter and promote any theme that appears five times.

**Jurisdictions:** SG, MY, TH, PH, VN, ID, IN, CN, HK, TW, JP, KR, AU, NZ, plus APJC-wide. Add others only when a card needs one.

The who’s-who view comes free from these columns: group by Internal owner, then by Practice area and Jurisdiction, and you have an expertise map with evidence behind every entry.

## Storage: options and recommendation

Use a SharePoint list (Microsoft Lists) on a dedicated, legal-only SharePoint site. It is the only option that gives typed metadata, approval workflow, per-site permissions, version history and Purview controls together, and the work AI can be scoped to it. Before building, ask legal ops whether ADI already runs a matter-management or CLM tool with a knowledge module; if it does, the cards may belong there instead.

| Option | Strengths | Weaknesses | Verdict |
| --- | --- | --- | --- |
| SharePoint list on a restricted site | Metadata filters, content approval, version history, labels, Power Automate reminders, CSV import | Plain list UI; rich text is limited | Recommended |
| SharePoint pages, one per card | Reads well, indexes well for Copilot | No real metadata or filtering; hard to maintain at scale | Use only as a mirror if Copilot reads the list poorly |
| Loop workspace | Fast to edit, feels modern | Weak permissions granularity, labels and retention less mature, easy to overshare by link | No |
| Teams wiki or OneNote | Familiar | Teams wiki is retired; OneNote has no metadata | No |
| Matter or CLM system | Already has matter data and access rules | Depends on what ADI runs; may be costly to extend | Check first |

**Two lists, not one.** Keep Standard and Pointer-only cards in the main list. Put Restricted cards in a second list on the same site with its own permissions. Item-level permissions inside one list break down at scale and are easy to get wrong.

**Privilege header.** Put this at the top of the list’s description, the site home page and every exported view: “Privileged and confidential. Legal advice prepared by in-house counsel. Legal Department only. Do not forward.” Treat the header as hygiene, not protection. In-house privilege is uneven across APJC: Singapore, Hong Kong and Australia recognise it, while China, Japan and Korea give little or none. Write every card as if it could be produced in a weak-privilege jurisdiction.

**Sensitivity label.** Ask IT to apply the highest confidential label as the site’s container label: no guest access, no external sharing, no “anyone” links, and download blocked on unmanaged devices.

**Retention.** Cards are derived knowledge, not the record of advice, so the source emails and files stay the record. Ask records management whether the list needs its own retention label (for example keep while active, delete two years after Retired) and how legal holds apply to it, since a searchable summary of advice can itself fall under a hold.

## Access control and walls

The permissions on the list are the whole control, because Copilot and Claude only show a user what that user can already open. Get the permissions right and the AI layer inherits them.

| Tier | What it holds | Who can read | Who can edit |
| --- | --- | --- | --- |
| Standard | Approved cards on settled and judgment-call positions | Legal-only security group | Card owner and curators |
| Restricted | Active disputes, closed deals with sensitive terms, regulator engagement | Named group: GC leadership plus named lawyers | Card owner and GC leadership |
| Pointer-only | “Ask Z” lines for walled matter types, with no facts, parties or dates beyond the year | Legal-only security group | Card owner |
| Never stored | Live investigations, MNPI, individual HR matters, unannounced deals | Nobody | Nobody |

- **Legal-only group.** Use an Entra security group, ideally dynamic on the HR department attribute “Legal”, owned by legal ops. Avoid a Microsoft 365 group or Team, whose membership drifts and whose files are easy to share.
- **Drafts stay private.** Turn on content approval with “drafts visible only to author and approvers”, so harvested cards are invisible until approved.
- **Owner per card.** The internal owner answers questions, gets review reminders and confirms or retires the card. Curators (one per sub-team plus legal ops) can edit any card.
- **Pointer cards for investigations stay generic.** Even “TH, 2025, investigation” can identify a matter. Use “Z has handled internal investigation matters across APJC; ask him” and nothing narrower.
- **Audit.** Ask IT to keep Purview audit logging on the site and to run a quarterly Entra access review of both groups. Owners of the Restricted list review its membership monthly.
- **No guests, no external sharing,** set at site level so no one can override it per item.

## Pointing the work AI at the store

Build one agent, “Legal Brain Trust”, whose only knowledge source is the legal site, and share it with the legal-only group. It answers from approved cards, cites the Card ID and owner, and sends people to the owner when no card fits.

- **Copilot.** Build a declarative agent in Copilot Studio or Agent Builder with the SharePoint site as its only knowledge source and web search off. Test in the pilot whether it retrieves list rows well. If it does not, add a Power Automate flow that mirrors each approved card to a page or document in a library on the same site, and point the agent there.
- **Enterprise Claude.** Use a Project shared only with Legal, with the agent instructions below. Connect it to the site if IT has enabled the Microsoft 365 connector. Otherwise upload a monthly CSV export, accepting that it is a static copy whose access you must manage on the Project itself.

### Agent instructions

```
You are the Legal Brain Trust for the APJC Legal department. You answer only from the approved knowledge cards in your knowledge source. You do not use general knowledge or the web for a legal position.

For every answer:
1. Give the bottom line from the most relevant card or cards, with Card ID, owner, jurisdiction and date of advice.
2. If a card is past its Review by date or marked Needs review, say so first and tell the user to confirm with the owner.
3. If cards conflict, show both and name both owners.
4. If no card fits, say "No card on this" and suggest who to ask, using owners of cards in the same practice area and jurisdiction.
5. For "who knows X" questions, list owners ranked by number of approved cards in that area and jurisdiction, with their two most recent card titles.
Never reveal Restricted or Pointer-only details beyond what the card itself says. End every answer with: Privileged and confidential. Legal Department only.
```

### Questions it should handle

```
Has anyone advised on accepting uncapped liability with a Korean distributor?
Who in Legal knows Thai data protection best?
What is our current position on AI-generated code in customer deliverables?
Show me everything on Philippines manufacturing permits since 2025.
```

## Rollout to the team

Run it in four phases, each with a gate, so the department only sees a version that already works.

1. **You alone, about 3 weeks.** Run all eight quarters. Record hours spent, cards drafted, cards approved, and how many cards Prompt 4 caught. Gate: under 6 hours, at least 40 approved cards, zero wall breaches in your own review.
2. **Three volunteers, about 4 weeks.** Pick different practice areas and countries, for example a commercial lawyer in SG, a compliance lawyer in PH or TH, and one from North Asia. Tune the taxonomy and prompts from what they hit. Gate: same numbers, and the agent answers 8 of 10 test questions correctly.
3. **Sign-off.** Take the pilot numbers to the legal leadership table. Get IT (site, label, agent), information security, records management and data protection to confirm the setup in writing. In-country data transfer rules may matter for some APJC teams, so ask data protection to confirm the tenant location is fine.
4. **Department waves.** One sub-team at a time, with a 45-minute kickoff, a three-week harvest window and a named curator.

**One-page instruction for each lawyer** should cover: why it exists (stop reinventing the wheel, show expertise), the eight-window schedule, where the prompt pack lives, the hard exclusions in plain words, the two-minute review rule, how to import approved rows, and who the curator is.

**Prompt pack.** Keep Prompts 0 to 5, the delta prompt and the agent instructions as a versioned page on the legal site, owned by legal ops. Lawyers copy from there, never from an old email, so everyone runs the current version.

**Quality bar for an approved card:** a colleague can act on the bottom line alone; jurisdiction, date and review date are set; no non-lawyer is named; the source pointer works. Curators spot-check 10% of each wave and send back cards that miss.

**Make it stick.** Put “cards current” in each lawyer’s objectives, have leadership publish first, and show the who’s-who view at a team meeting once the first wave is in.

## Refresh cadence

The store stays useful only if it is kept current, so refresh runs on four clocks.

- **Quarterly delta harvest.** Each lawyer runs the prompt below on the last quarter, about 30 minutes in the first two weeks of each quarter.
- **Monthly expiry reminders.** A Power Automate flow emails each owner the cards whose Review by date falls in the next 30 days. The owner picks Confirm (new review date), Update (edit and re-approve) or Retire. Unanswered cards flip to Needs review after 30 days, and the agent warns on them.
- **Departures and moves.** Add one exit-checklist step: run a final delta harvest, then move card ownership to the manager or successor while keeping the original author’s name on the card. New joiners read the cards for their area in their first month.
- **Law changes.** When a regulator or court shifts a position, the curator filters by practice area and jurisdiction and marks affected cards Needs review. Your AI regulation horizon scanner can feed this for the AI and data cards.
- **Annual tidy.** Review the taxonomy, merge duplicates, archive Retired cards.

### Quarterly delta prompt

```
Apply the rules in Prompt 0. Look at my email, Teams and files from [START] to [END].

Part A: List new matters as in Prompt 1.
Part B: Here are my current approved cards: [paste Card ID, title, bottom line, review date]. For each, tell me if anything in this period changes, confirms or contradicts the bottom line, with source locations.
Part C: Draft new cards for new issues using the Prompt 3 schema, then run the Prompt 4 screen and Prompt 5 self-review on them.
Output one table of new cards and one table of changes to existing cards.
```

## Risks, the case against, and conviction

The recommended design is worth building, at conviction 7/10. The expertise map part alone is 8.5/10; sustained department-wide card upkeep without a named owner in legal ops is only 5/10.

| Risk | Mitigation |
| --- | --- |
| A searchable summary of advice is discoverable where in-house privilege is weak | Write cards as if produced; keep facts thin and positions general; keep Restricted small |
| A walled matter leaks into a card | Hard exclusions in every prompt, Prompt 4 screen, human gate, curator spot-checks |
| Stale advice gets reused as current | Review-by dates, monthly reminders, agent warns on expired cards |
| The AI invents or overstates a position | Source pointer on every card, Prompt 5 support check, “No settled view” allowed |
| Personal data about colleagues or counterparties | Roles not names; data protection sign-off before wave 1 |
| Adoption fades after the launch | Objectives, leadership goes first, quarterly cadence kept to 30 minutes |
| One breach exposes the department’s thinking | Legal-only group, label with no external sharing, quarterly access review |

### The case against

- **Rot outruns upkeep.** Most knowledge bases die within two years because nobody owns maintenance. Without a named owner in legal ops, this one will too.
- **The cards may be the least valuable part.** For a department of this size, knowing who has handled what may deliver most of the value. A plain expertise map (owner, practice areas, jurisdictions, example issue titles, no bottom lines) needs a tenth of the effort and carries almost no privilege risk.
- **Lawyers resist writing down judgment calls,** especially ones they would hedge in person. Expect thin bottom lines from some colleagues.
- **A tool may already exist.** If ADI’s matter-management system or DMS can do this with some configuration, a parallel store adds a second place to keep current.

### What this means for the build

Start with the expertise map, harvested by the same prompts with the bottom line left out, and add full cards for settled positions only after the pilot shows lawyers will keep them current. This keeps the upside, halves the privilege exposure, and gives you real numbers before asking the department to commit.
