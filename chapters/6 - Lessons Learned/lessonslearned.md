# Lessons Learned

The incident is over. The systems are back, the executives have stopped calling, and everyone is exhausted. The temptation now is to close the ticket, take a long weekend, and never think about this again.

Don't. This is the phase where the pain you just went through gets converted into something useful. An organization that skips it pays for the same incident twice, and the second one is usually worse because the attacker has had time to read your notes.

Lessons learned, which DAIR calls the **Debrief**, has 3 jobs:

1. **Document what happened,** accurately enough that someone can rely on it a year from now.
2. **Understand why it happened,** including root causes and the contributing factors around them.
3. **Change something,** so the next incident is shorter, cheaper or never happens.

If you only produce a document, you did job 1 and skipped the two that matter.

> **The phases loop.** Debrief starts after the response loop (scope, contain, eradicate, recover) has finished: no new indicators are turning up, and decision-makers agree it is time to wrap up. If new evidence appears during the debrief, go back around the loop. Then finish the debrief.

---

## Step 1: Confirm you are actually done

Before the debrief starts, confirm:

- [ ] The response loop is complete: no new indicators of compromise for an agreed period, and monitoring is clean.
- [ ] Critical systems are restored and validated.
- [ ] Decision-makers have approved moving to debrief.
- [ ] Any **residual risk** leadership chose to accept is written down, with a name next to it.

### Pick the depth of debrief

Not every incident deserves a 40-page report. Match the effort to the incident, using thresholds you define *before* an incident (number of systems, data exposure, notification obligations, duration, business impact).

| Type | When | What you produce |
|---|---|---|
| **Lightweight** | Small, contained incident, no external obligations | Debrief section in the ticket: what happened, what worked, what to fix, who attended, manager sign-off |
| **Formal** | Significant incident, regulatory, legal or customer impact | Full timeline, after-action review, executive summary, technical report, tracked recommendations |
| **Phased** | The team is spent, or the facts are still arriving | Capture the essentials now; schedule deeper analysis for a set date, guided by your risk tolerance |

Write down which type you chose and why.

### Talk to Legal before you write

Incident documentation can become evidence in litigation, regulatory inquiries or insurance disputes. Before anyone starts writing the candid "here is everything we got wrong" report, ask counsel:

- Which documents should be created under **attorney-client privilege or direction of counsel**, if any? (Whether and how privilege holds up varies by jurisdiction and facts, so this is a question for your lawyers, not a rule from this guide.)
- What are the **retention requirements** (regulatory, contractual, litigation hold)?
- What should the report say about facts and root cause, and who may see it?
- Is law enforcement or a regulator involved in a way that changes what you document?

Candor and defensibility are not opposites, but you should decide the structure *before* you write, not after.

---

## Step 2: Clean up what you created

Incidents leave a mess. Some of it is an attack surface.

**Evidence**

- Inventory everything collected: disk images, memory captures, packet captures, log exports, exported mailboxes, screenshots, notes.
- Ask Legal how long to keep each category. A litigation hold overrides any normal retention schedule.
- Keep artifacts with long-term value (malware samples, IOC sets, memory captures that make good training material), with proper handling and access control.
- Securely destroy what you are not required or allowed to keep, and **log the destruction.**
- Maintain chain of custody records through the whole life of the evidence.

**Temporary accounts and elevated access**

- Disable or delete the break-glass, emergency and responder accounts you created.
- Revoke elevated privileges granted to responders and outside consultants.
- Rotate any shared secrets handed out during the response.
- Record every disposition with a timestamp.

**Temporary monitoring and tooling**

- Decide for each temporary rule, agent, tap or log source: promote to permanent, or remove.
- Keep the ones that close a real visibility gap, **but** assess the cost (performance, alert volume, storage) and give each an owner.
- Remove the ones that add noise without value. Document the decision either way.
- Make sure the consultants' and vendors' tools and agents are gone from your systems.

---

## Step 3: Build the single, true timeline

During the response, your information lives in tickets, chat channels, email threads, shared docs, personal notes and heads. Collect it all now, while memories are fresh.

1. **Gather:** tickets, chat exports, shared docs, emails, forensic reports, tool output, decision records, and communications to stakeholders. Ask every responder for their personal notes.
2. **Assemble one timeline.** Use [the template in Cheat Sheets](../7%20-%20Cheat%20Sheets/index.md#incident-timeline-template). Put everything in **UTC**, with timezone noted for source systems.
3. **Separate three kinds of entries:** attacker actions, defender actions, and business events (such as an executive notification or a customer call).
4. **Mark confidence.** Each event should say how you know: logged (high), artifact-based (medium), inferred (low), or reported by a person (check it).
5. **Reconcile conflicts.** Clock skew, timezone mistakes and memory all produce disagreements. Resolve them or document them.
6. **Walk the timeline with the key responders** and fix what they correct.
7. **Record key decisions:** what was decided, by whom, what the alternatives were, and what information was available at the time. Include the decisions that turned out wrong. Judging them with hindsight is how a blameless review turns into a blame review, so record *what was known then*.

A good timeline answers: when did the attacker get in, when did we detect it, when did we contain it, and when were we done? That feeds the metrics next.

---

## Metrics worth capturing

Numbers are how you win budget and prove progress. Capture them consistently, in the same format every time, so you can compare incidents.

**Time metrics**

| Metric | Definition |
|---|---|
| Time to detect | Attacker's first activity to detection |
| Time to respond | Detection to resolution |
| Time to contain | Detection to attacker activity stopped |
| Time to eradicate | Containment to removal complete |
| Time to recover | Detection to all systems restored |
| Total lifecycle | Initial compromise to verified resolution |

**Scope and impact**

- Systems affected (servers, endpoints, cloud resources)
- Accounts compromised or reset
- Data exposed (record counts, classification, regulated categories)
- Business impact (hours of disruption, revenue impact, users affected)
- Whether notification was required, to whom, and when

**Resources**

- Staff hours, by team
- External support (IR firm, legal, forensics, PR)
- Tooling and infrastructure costs
- Any extortion payment (if applicable, and as advised by counsel)

> **A word of caution on numbers.** "Time to detect" is only as good as your estimate of when the attacker got in. If you do not know, say "at least X." A confident wrong number is worse than an honest range.

Track the trend across incidents, not just single values. One incident is an anecdote.

---

## Step 4: Run the After-Action Review (AAR)

The after-action review is the meeting where learning happens. Schedule it within 1 to 2 weeks of closing the incident, while the details are fresh and before everyone has moved on.

### Set it up

- **Invite everyone who touched the response:** security, IT operations, network, application owners, help desk, legal, comms, HR where relevant, and a business representative.
- **Name a facilitator who is not the incident commander** if you can. People speak more freely, and the commander gets to participate.
- **Name a note-taker.**
- **Prepare a timeline visual and a one-page summary.** Send it ahead.
- **Set the ground rules, out loud: blameless.**

### Blameless does not mean consequence-free

A blameless review focuses on **systems, processes and conditions**, not individuals. People make mistakes inside systems that allowed or encouraged them: unclear runbooks, missing controls, understaffing, alert fatigue, perverse incentives. "Bob should have caught it" is not a finding. "Our alert for this was routed to a mailbox nobody reads" is a finding.

If a case of actual misconduct or repeated negligence surfaces, handle it **separately** through HR, not in the AAR. Mixing the two will ensure nobody tells you the truth next time.

### The 5 core questions

1. **What was supposed to happen?** Compare against the IR plan, playbooks and procedures.
2. **What actually happened?** Walk the timeline.
3. **Why were they different?** Separate plan failures (the plan was wrong or missing) from execution failures (the plan was fine but not followed, or not followable).
4. **What worked well?** Keep it. This question is not politeness: practices you do not name tend to get lost.
5. **What should we do differently?** Concrete, owned, dated.

### Questions to ask in the room

- How did we first find out? Could we have found out sooner? What would have been needed?
- Where did we lack visibility (logs, telemetry, retention)?
- Which decisions were slow, and why? (Authority? Information? Fear?)
- Did people know their roles? Did the right people join fast enough?
- What did the tools do well? Where did they fail or mislead?
- Did our communication plan work (internal, executive, customers, regulators)?
- Did anything in the plan not match reality? (Out-of-date contacts, systems missing from inventory, runbooks nobody had seen.)
- What did we have to improvise?
- How did the team hold up? Fatigue, handoffs, staffing, on-call load?
- What would have made recovery faster?

### Turn comments into recommendations

For each improvement:

- **State the problem and the proposed change** in one or two sentences.
- **Give it an owner** (a person, not a team) and a **target date**.
- **Categorize it:** immediate (days), short-term (weeks to a quarter), long-term (project).
- **Prioritize by risk reduction and effort.** A cheap fix for a serious gap goes first.
- **Note what you decided not to do** and why.

A sample recommendations table:

| # | Finding | Recommendation | Owner | Due | Priority | Status |
|---|---|---|---|---|---|---|
| 1 | No command-line logging on servers | Enable process creation auditing with command line and forward to SIEM | Name | Date | High | Open |
| 2 | Contractor VPN accounts exempt from MFA, no owner | Remove exemption, assign account owners, review quarterly | Name | Date | High | Open |
| 3 | IR contact list had 4 wrong phone numbers | Verify contacts quarterly; test the call tree | Name | Date | Medium | Open |

### Record the outcome

Write up who attended, a summary of the discussion, the findings, the recommendations with owners and dates, and any unanswered questions that need more investigation. Schedule the follow-up reviews **before the meeting ends.**

---

## Step 5: Write the reports (when warranted)

### Lightweight

Add a short debrief to the ticket: what happened, what worked, what to fix, who attended. Get your manager's sign-off and close it.

### Formal: decide purpose and audience first

Before writing, decide who reads this, what decisions it should inform, how widely it will be shared, and whether it needs to meet evidentiary standards. Check whether any regulatory or contractual obligation (HIPAA, PCI DSS, GDPR, customer contracts, cyber insurance) requires specific content or retention. Then decide whether you need one document or two. Usually, you need two.

**The executive summary (1 to 3 pages)**

- What happened, in plain language
- Business impact
- Key findings
- A few headline metrics
- **Recommendations expressed in business terms:** what the opportunity is, the benefit, the cost, the time and the resources
- **The decisions you need from leadership**
- A pointer to the technical report

If your executive summary needs a glossary, it is not an executive summary.

**The technical report**

- Full timeline of attacker activity and response actions
- Attack analysis mapped to a framework such as [MITRE ATT&CK](https://attack.mitre.org/)
- Affected assets, compromised identities and IOCs
- Root cause analysis and contributing factors
- Detailed recommendations with implementation guidance
- Appendices: queries, artifacts, supporting evidence

Keep facts, analysis and opinion visibly separate. Label hypotheses. Say what you do not know. It is far better to write "we could not determine how the attacker obtained the credential" than to guess.

> The NIST guidance in [SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) treats lessons learned as an *ongoing* part of risk management and not a final step. Feed improvements into your processes continuously, not just in a post-incident meeting.

---

## Step 6: Present to the people who can say yes

A report nobody acts on is just a document. Schedule a briefing with the people who control budget, priorities and policy, within 1 to 2 weeks of finishing.

- **Invite decision-makers**, not only the people who already agree.
- **Walk the story:** timeline, impact, findings, then recommendations.
- **Speak in risk and cost,** not tool names.
- **Be honest** about what went well and what did not. Executives can tell when a report is polished into meaninglessness.
- **Leave room for questions,** and capture the decisions, approvals and action items live.
- **Send the summary of decisions and action items within 24 to 48 hours.** Record what was approved, changed or deferred, and who owns each item.

---

## Step 7: Make the improvements actually happen

Most lessons learned programs fail at this step. The AAR was great, the list was long, and 6 months later nothing has changed.

**Put the recommendations in the same system the rest of the work lives in.** If your security roadmap is in a project tracker, the recommendations go there with owners and dates. A spreadsheet in a folder is a graveyard.

**Update the things that govern response:**

- **IR plan and playbooks.** Fix what did not match reality. Add playbooks for incident types you were missing.
- **Contact lists, roles, escalation paths and authority levels.**
- **Detection and logging.** Add the detections you wished you had, fix the retention you ran out of, add the log sources you needed.
- **Asset and identity inventory.** The systems you did not know about are your best clue to where the next incident starts.
- **Hardening and patching** priorities, informed by the actual attack path.
- **Third-party and vendor requirements,** if a vendor was involved.
- **Training and exercises.** Turn the incident into a tabletop scenario. Your team now has a realistic one that is *specific to your environment*. See [Preparation](../1%20-%20Preparation/preparation.md) for how to run exercises.

**Share what you can.** With Legal's approval, share IOCs and techniques with your ISAC, industry peers and relevant government partners. You benefited from someone else's reporting. Return the favor.

### Follow up on a schedule

- Put **30, 60 and 90-day** reviews on the calendar with leadership attendance.
- At each, review status against the recommendations, unblock owners, and escalate stalled items to whoever can fix them.
- Close the debrief only when immediate items are done, long-term items are in the planning cycle, documentation is archived per retention policy, and your metrics and trend tracking are updated.

---

## What good looks like

You can tell a lessons learned process worked if, after the next incident:

- Detection was **faster** because of a log source or alert you added.
- The right people showed up without a hunt for phone numbers.
- Nobody had to ask "who decides this?"
- The same root cause did not bite you again.
- The timeline was easier to build because you kept better notes.

And if the next incident is an entirely new kind of problem, at least the team has a habit of learning from them.

---

## Common lessons learned mistakes

- **Skipping it** because everyone is tired. Schedule it before the incident closes.
- **Waiting too long.** After 3 weeks, nobody remembers what actually happened.
- **Turning it into a blame session.** People stop telling you the truth, permanently.
- **A giant report nobody reads.** Write the executive summary first.
- **Findings with no owners or dates.** They are wishes.
- **Fixing only the symptom.** "Patch the server" is not a root cause fix if the patching process was the problem.
- **Forgetting what went well.** You will accidentally dismantle your best practices.
- **Not involving Legal early.** Then not being able to share or retain what you wrote.
- **Letting the evidence pile up.** Review retention, then destroy what you should, and log it.
- **Never following up.** The 30/60/90 reviews are the difference between a process and a ceremony.

---

## Quick reference: debrief, in 1 page

| Step | Question | Done |
|---|---|---|
| 1 | Response loop finished; decision-makers agree; residual risk documented | ☐ |
| 2 | Debrief depth chosen (lightweight, formal, phased); Legal consulted | ☐ |
| 3 | Evidence inventoried; retention and destruction decided and logged | ☐ |
| 4 | Temporary accounts, access and monitoring dispositioned | ☐ |
| 5 | Timeline assembled in UTC, confidence marked, decisions recorded | ☐ |
| 6 | Metrics captured consistently | ☐ |
| 7 | AAR held within 1 to 2 weeks, blameless, 5 core questions answered | ☐ |
| 8 | Recommendations have owners, dates and priorities | ☐ |
| 9 | Reports written for the right audiences | ☐ |
| 10 | Findings presented to decision-makers; decisions recorded in 24 to 48 hours | ☐ |
| 11 | Plans, playbooks, detections and training updated | ☐ |
| 12 | 30/60/90-day follow-ups scheduled | ☐ |

---

## References

- Joshua Wright, [*Dynamic Incident Response*](https://dynamicincidentresponse.com) (CC BY 4.0): Debrief activity. The debrief objectives, metric definitions, AAR questions and follow-up cadence in this chapter are adapted from his framework and rewritten in my own words.
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), Incident Response Recommendations and Considerations for Cybersecurity Risk Management
- [CISA Federal Government Cybersecurity Incident and Vulnerability Response Playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Google SRE Workbook: Incident Response](https://sre.google/workbook/incident-response/)

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
