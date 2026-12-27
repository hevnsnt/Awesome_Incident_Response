# Incident Response Plan (Template)

> A complete, fill-in-the-blanks IRP. Copy this file, replace every `<PLACEHOLDER>`, delete what does not apply, get it signed by an executive, and **exercise it**. A plan nobody has rehearsed is a work of fiction.

How to use this template:

- Search for `<` to find every field you must fill in.
- Keep one copy somewhere that still works when your network, email, and chat do not (printed, or on an offline device, or a separate cloud account). Say where in section 12.
- This template is not legal advice. Have counsel review sections 8 and 9 for your jurisdictions and industry.
- Notification deadlines in section 9 were checked against primary sources on **December 27, 2026**. Laws change. Review that section at least quarterly.

Version: `<1.0>`  Owner: `<NAME, TITLE>`  Approved by: `<EXECUTIVE>`  Approval date: `<DATE>`  Next review: `<DATE, at most 12 months out>`

---

## 1. Purpose and scope

**Purpose.** Define how `<ORGANIZATION>` detects, declares, handles, and learns from information security incidents, so that harm to people, operations, and data is limited and legal duties are met.

**Scope.** Applies to all employees, contractors, and third parties with access to `<ORGANIZATION>` systems and data, and to all systems, cloud services, OT, and physical locations we own or operate. Exclusions: `<LIST, e.g., acquired subsidiary until onboarded>`.

**Authority.** The Incident Commander (IC) may take emergency actions, including disconnecting systems and suspending accounts, without prior approval from system owners. Authority comes from `<POLICY NAME / EXECUTIVE SPONSOR>`.

## 2. Response model

Incident response runs in six phases, and they **loop**. You scope, contain, and eradicate, and then new evidence shows more affected systems, and you go around again. Do not wait for a complete picture before acting, and do not close an incident until the last loop finds nothing new.

1. **Preparation:** people, tools, access, logging, contacts, exercises.
2. **Identification:** detect, verify, triage, declare, set severity.
3. **Containment:** limit spread and damage, after preserving evidence.
4. **Eradication:** remove the attacker's access and tools; fix the cause.
5. **Recovery:** restore service, validate, monitor.
6. **Lessons learned:** debrief, fix, update this plan.

Scope-contain-eradicate looping follows the dynamic approach in Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0). The structure aligns with [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

**Two standing rules.**

- **Order of volatility.** Capture memory and live state before disk, disk before logs that roll, before you power off, wipe, or reimage anything.
- **Do not tip off the attacker.** Prepare containment and execute it together where you can. Partial resets teach the attacker what you know.

## 3. Definitions

| Term | Meaning |
|---|---|
| Event | Any observable occurrence in a system or network. |
| Alert | An event flagged by a tool or person as worth review. |
| Incident | An event, or set of events, that violates or threatens security policy, or harms or threatens harm to systems, data, or people. |
| Declared incident | An incident formally opened by the IC with a severity and a log. |
| Breach | Per applicable law, usually unauthorized access to or acquisition of protected data. Legal determination, made by Legal. |
| IC | Incident Commander. Runs the response. |
| Aware / discovery / determination | Legal triggers for notification clocks. They differ by law. Legal decides when each occurred. |

## 4. Severity matrix

Assign severity at declaration and re-assess at every status update. Go **up** early. Downgrading is cheap, a late escalation is not. If two rows fit, pick the higher.

| Severity | Criteria (any one) | Examples | Initial response time | Who is told | Update cadence |
|---|---|---|---|---|---|
| **SEV1 Critical** | Threat to life or safety; major disruption of critical operations; confirmed large-scale data theft or regulated data exposure; active ransomware spreading; compromise of identity infrastructure (domain controllers, IdP, CA); legal notification likely; material impact possible. | Ransomware on production; domain admin compromise; OT process affected; confirmed exfiltration of customer records | Immediately, 24/7. IC engaged within `<15 min>`. | CISO, CEO, General Counsel, Board chair `<via CEO>`, insurer, comms | Every `<1 hour>` |
| **SEV2 High** | Confirmed compromise of important systems or sensitive data, limited spread; significant business impact but workarounds exist; credible extortion; confirmed insider misuse; third-party compromise with access to us. | Compromised admin or executive mailbox; vendor breach with live access; extortion with sample data | Within `<30 min>` | CISO, General Counsel, affected business owner, IT lead | Every `<4 hours>` |
| **SEV3 Medium** | Confirmed malicious activity contained to a few non-critical systems or accounts; no sensitive data indicated; limited impact. | Single phished account, no data access; commodity malware on one endpoint; cryptojacking on a test server | Within `<4 hours>`, business hours | Security manager, system owner | Daily |
| **SEV4 Low** | Suspicious or policy-violating activity with no confirmed compromise; near miss. | Blocked phishing, failed brute force, lost encrypted and locked device | Next business day | Security queue | At closure |

**Automatic escalation triggers (raise to at least SEV2):** any evidence of data leaving the organization; any sign of compromise of privileged or identity systems; any threat or demand received; any OT or safety system involvement; any regulated data involved; a contact from law enforcement or a journalist.

## 5. Roles and responsibilities

One person can hold more than one role in a small team, but write down who is doing what, and name a backup for each.

| Role | Primary | Backup | Responsibilities |
|---|---|---|---|
| **Incident Commander (IC)** | `<NAME>` | `<NAME>` | Runs the incident, sets severity, assigns tasks, makes calls, keeps the status cadence. Does not do hands-on work. |
| **Technical Lead** | `<NAME>` | `<NAME>` | Directs investigation and technical response; owns scope, containment, and eradication plans. |
| **Analysts / forensics** | `<TEAM or retainer>` | | Collect and analyze evidence; maintain chain of custody. |
| **IT / Infrastructure lead** | `<NAME>` | `<NAME>` | Executes containment and recovery on systems, network, identity, cloud. |
| **Scribe** | `<NAME>` | `<NAME>` | Keeps the incident log: times (UTC), actions, decisions, who did what. |
| **Legal / General Counsel** | `<NAME>` | `<OUTSIDE COUNSEL>` | Privilege, regulatory duties and clocks, law enforcement contact, contracts, notification decisions. |
| **Communications lead** | `<NAME>` | `<NAME>` | Internal and external messaging; media; approved statements only. |
| **HR lead** | `<NAME>` | `<NAME>` | Employee-related incidents; interviews; discipline; staff communications. |
| **Executive sponsor** | `<NAME>` | `<NAME>` | Decisions on business risk, payments, shutdowns, public statements. |
| **Business owner(s)** | per system | | Impact, priorities, manual workarounds, restore order. |
| **Privacy officer / DPO** | `<NAME>` | | Data subject impact; privacy regulator notices. |
| **Physical security** | `<NAME>` | | CCTV, access logs, on-site safety, law enforcement on site. |
| **OT / plant safety lead** (if applicable) | `<NAME>` | | Safe state of the process; approves any action on OT. |
| **Finance / procurement** | `<NAME>` | | Payments, bank recalls, emergency purchasing, insurance claim. |
| **External partners** | `<DFIR RETAINER, OUTSIDE COUNSEL, INSURER BREACH COACH, NEGOTIATOR IF ANY>` | | Contacts in section 11. |

## 6. Escalation and communications

**Who can declare an incident:** anyone on the security team; the IC; the CISO. Any employee can *report*.

**How to report:** `<PHONE NUMBER, EMAIL, CHAT CHANNEL, TICKET QUEUE>`, 24/7 path: `<PAGER / ON-CALL>`.

**Escalation path**

1. Reporter -> Security on-call (`<contact>`).
2. Security on-call verifies and triages, opens a ticket, and sets a provisional severity within the time in section 4.
3. On SEV3 or higher: declare the incident, name an IC, create the incident channel and log.
4. On SEV2 or higher: IC pages the CISO and General Counsel.
5. On SEV1: CISO pages the CEO and executive sponsor; Legal contacts outside counsel and the insurer; Communications is activated.

**Out-of-band channel.** If email, chat, or voice may be compromised, move to `<ALTERNATE: e.g., Signal group, separate tenant, phone bridge>`. Pre-register the people who need it.

**Communication rules**

- Say "incident" and "investigating." Do not say "breach," "hack," or "stolen" in writing until Legal agrees.
- Mark legal-sensitive material `<PRIVILEGED & CONFIDENTIAL, prepared at the direction of counsel>` where Legal advises.
- Need-to-know only. No speculation in open channels.
- Only the Communications lead and designated executives speak externally.
- Do not contact the attacker. Do not pay any demand without Legal, the executive sponsor, and sanctions screening.
- Do not use public AI tools with incident data. Use `<APPROVED PRIVATE TOOL>` only.

## 7. Procedures by phase

### 7.1 Preparation (always)

- [ ] This plan approved, current, and accessible offline (section 12).
- [ ] Contact list tested in the last 6 months (section 11).
- [ ] DFIR retainer, outside counsel, and insurer breach hotline in place.
- [ ] Logging: identity, endpoint, cloud, email, DNS, proxy, firewall, SaaS audit; central and tamper-resistant; retention of at least 90 days, longer where you can. Cloud data-plane logs (such as S3 data events) turned on **before** you need them.
- [ ] Asset and data inventory; map of where regulated data lives.
- [ ] Backups: offline or immutable, restore tested.
- [ ] Break-glass accounts, documented and monitored.
- [ ] Forensic toolkit and storage for images, with a chain-of-custody form.
- [ ] Tabletop exercise at least `<twice>` a year; one functional exercise a year.
- [ ] Playbooks reviewed (section 10).

### 7.2 Identification

1. Receive the report or alert; record time and source.
2. **Verify:** is it real? Gather minimal evidence without altering systems.
3. **Triage:** assess scope, data involved, business impact; assign provisional severity.
4. **Declare:** IC named, incident ID assigned, log and channel opened.
5. Start the **notification clock tracker** (Appendix B) and ask Legal to define "aware" and "discovery" times.
6. Pick the relevant playbook(s).

### 7.3 Containment

1. **Preserve evidence first:** memory, disk images or snapshots, key logs exported. Exception: when safety or severe ongoing harm requires immediate action. Record why.
2. Decide short-term containment (isolate hosts, disable accounts, block IPs) and **sequence it** so the attacker is not tipped off by a partial action.
3. Check business and safety impact with owners before cutting. For OT, the OT safety lead approves.
4. Execute, verify, and log.
5. Return to scope: new evidence means a new loop.

### 7.4 Eradication

1. Remove persistence, malware, rogue accounts, and malicious configuration.
2. Rotate credentials and secrets, not only the ones known to be used.
3. Fix the root cause (patch, config, access).
4. Rebuild rather than clean where trust is uncertain.
5. Re-hunt for indicators. If found, return to scope.

### 7.5 Recovery

1. Restore from known-good sources in the order the business owner sets.
2. **Validate** before returning to production: integrity, clean scans, expected behavior, logs flowing.
3. Increase monitoring for `<30>` days, or longer where the attacker had high privilege.
4. IC declares recovery complete and the Technical Lead signs off.

### 7.6 Lessons learned

- Hold the debrief within `<10 business days>` of closure. Blameless.
- Cover: timeline, what worked, what did not, detection gaps, decisions, evidence handling, legal timing, cost.
- Produce an action list with owners and due dates. Track to closure.
- Update this plan and playbooks. Share what you can with peers (ISAC, CISA) after Legal agrees.

## 8. Evidence handling and legal hold

- Every item gets: description, source, collector, date and time (UTC), hash, storage location. Use the chain-of-custody form in Appendix C.
- Work on copies. Hash originals before and after.
- Legal issues holds for relevant data and suspends deletion policies.
- Insider or HR matters: Legal and HR approve before searching personal data or devices.
- Law enforcement contact only through the IC and Legal.
- Keep the incident log and documents for `<RETENTION PERIOD, set with Legal>`.

## 9. Notification table

**Status verified against primary sources on December 27, 2026. Legal confirms which of these apply and when each clock started.** Clocks usually start earlier than people expect and run in parallel. Weekends and holidays usually do not pause them, unless the rule says so.

| Regime | Who it applies to | Who is notified | Deadline | Trigger / notes | Source |
|---|---|---|---|---|---|
| **GDPR Art. 33** | Controllers handling personal data of people in the EU/EEA (and UK GDPR analog, check counsel) | Supervisory authority | Without undue delay and where feasible within **72 hours** of becoming aware; late notice needs reasons | Not required if unlikely to result in a risk. Processors notify controllers without undue delay. Phased reporting allowed. The Digital Omnibus proposal (96 hours, high-risk only) is **not law**: Council mandate adopted October 21, 2026, Parliament had not voted as of mid-December 2026. | [Art. 33](https://gdpr-info.eu/art-33-gdpr/) |
| **GDPR Art. 34** | Same | Affected individuals | Without undue delay | When the breach is likely to result in a high risk to individuals. | [Art. 34](https://gdpr-info.eu/art-34-gdpr/) |
| **SEC Form 8-K Item 1.05** | US public companies (6-K for foreign private issuers) | SEC (public filing) | **4 business days** after determining the incident is material | Determination must be made without unreasonable delay. Delay only if the US Attorney General determines disclosure poses a substantial risk to national security or public safety. Rules in force as of December 2026; rescission requests pending but no proposal issued. | [SEC](https://www.sec.gov/corpfin/cybersecurity), [C&DIs](https://www.sec.gov/rules-regulations/staff-guidance/compliance-disclosure-interpretations/exchange-act-form-8-k) |
| **HIPAA** | Covered entities; business associates | Individuals; HHS; media (large breaches); covered entity (from BA) | Individuals: without unreasonable delay, no later than **60 calendar days** after discovery. HHS: at the same time for **500 or more** individuals; for fewer than 500, within 60 days after the end of the calendar year. BA to covered entity: following discovery (contract may be shorter). | Applies to breaches of **unsecured** PHI. The Security Rule NPRM (Jan 2025) is not final; the 60 day rule is unchanged. | [45 CFR 164 Subpart D](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D) |
| **California Civ. Code 1798.82** | Businesses with California residents' data | Residents; Attorney General | Residents: within **30 calendar days** of discovery or notification. AG: sample notice within **15 calendar days** after notifying consumers, when more than 500 residents notified. | Effective January 1, 2026 (SB 446). Delay allowed for law enforcement needs or to determine scope and restore integrity. | [Statute](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.82.) |
| **Texas Bus. & Com. Code 521.053** | Persons holding Texans' sensitive personal information | Individuals; Attorney General | Individuals: no later than the **60th day** after determining a breach occurred. AG: as soon as practicable and no later than the **30th day** if at least **250** Texas residents. | AG notice via online form. | [Statute](https://statutes.capitol.texas.gov/docs/BC/htm/BC.521.htm) |
| **New York GBL 899-aa** | Holders of NY residents' private information | Affected persons; AG, Dept. of State, State Police | Within **30 days** after discovery | Check subdivisions for regulator notice requirements. | [Statute](https://www.nysenate.gov/legislation/laws/GBS/899-AA) |
| **Other US states** | All 50 states plus DC and territories | Residents; often AG or regulator; sometimes credit bureaus | **Varies** (many "without unreasonable delay," several fixed at 30, 45, or 60 days) | Legal maintains a state-by-state matrix `<LINK>`. | counsel |
| **NYDFS 23 NYCRR 500.17** | NYDFS-licensed entities | NYDFS Superintendent | Incident: **72 hours** after determining a cybersecurity incident occurred at the entity, an affiliate, or a third-party service provider. Extortion payment: notice within **24 hours** of payment; written explanation within **30 days**. | Continuing duty to update. | [500.17](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.17) |
| **NIS2 Art. 23** | Essential and important entities in the EU | National CSIRT or competent authority | Early warning within **24 hours** of becoming aware of a significant incident; incident notification within **72 hours**; final report within **one month** (progress report if ongoing) | Transposed by member state law. Check the national authority and form. | [Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html) |
| **DORA Art. 19 (RTS)** | EU financial entities | Competent authority | Initial notification as early as possible, within **4 hours** of classifying the incident as major and no later than **24 hours** from becoming aware; intermediate report within **72 hours** of the initial notification; final report within **one month** after the intermediate report | Weekend and bank holiday relief (next working day noon) does not apply to initial notice or intermediate reports by credit institutions and certain other entities. | [Delegated Reg. 2025/301, Art. 5](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng) |
| **CIRCIA** | US critical infrastructure entities (as defined in final rule) | CISA | **Not in force.** The proposed rule (April 4, 2024) would set 72 hours for covered incidents and 24 hours for ransom payments. | CISA says reporting is not required until the final rule takes effect and that it "continues to work on the final rule." Reports say the draft final rule went to OIRA review on October 1, 2026; no final rule found as of mid-December 2026. Voluntary reporting: [cisa.gov/report](https://www.cisa.gov/report), report@cisa.gov, 1-844-729-2472. | [CISA](https://www.cisa.gov/topics/cyber-threats-and-advisories/information-sharing/cyber-incident-reporting-critical-infrastructure-act-2022-circia) |
| **EU AI Act Art. 73** | Providers (and deployers) of high-risk AI systems | Market surveillance authorities | Immediately after establishing a causal link, and not later than **15 days** after awareness; **2 days** for widespread infringement or serious disruption of critical infrastructure; **10 days** on a death | Application dates of high-risk obligations were changed by Regulation (EU) 2026/1744. Legal confirms applicability. | [Art. 73](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-73) |
| **Sector and contract** | Pipelines, power, water, payment cards, government contractors, etc. | Sector regulator; card brands; customers; insurers | Varies | TSA pipeline directives, NERC CIP-008, PCI, federal contract clauses, and your customer contracts often have **shorter** clocks than law. Insurer notice is often short. Fill in `<LIST>`. | counsel |

The CIRCIA proposal numbers (72 hours, 24 hours) come from the 2024 NPRM and may change. Do not treat them as current law.

**Ransom payments.** Before any payment, Legal screens for sanctions exposure. OFAC's [updated advisory](https://ofac.treasury.gov/media/912981/download) explains the risk and mitigating factors. See also FinCEN [FIN-2021-A004](https://www.fincen.gov/resources/statutes-regulations/guidance/ransomware-advisory-2021).

## 10. Playbook index

Each playbook follows the same shape: signs, first 60 minutes, evidence, scope, contain, eradicate, recover, notify, mistakes.

- [Data breach and exfiltration](../playbooks/data-breach-exfiltration.md)
- [Extortion without encryption](../playbooks/extortion-without-encryption.md)
- [Insider threat](../playbooks/insider-threat.md)
- [Supply chain and third party](../playbooks/supply-chain-third-party.md)
- [Lost or stolen device and mobile](../playbooks/lost-stolen-device-and-mobile.md)
- [Physical security](../playbooks/physical-security.md)
- [OT and ICS](../playbooks/ot-ics.md)
- [AI and LLM systems](../playbooks/ai-and-llm-systems.md)
- [Deepfake and AI-enabled social engineering](../playbooks/deepfake-social-engineering.md)
- [Cryptojacking](../playbooks/cryptojacking.md)

Add rows for other playbooks `<LIST>`.

## 11. Contacts

Test this table twice a year. Include mobile numbers and an out-of-band method.

| Role / organization | Name | Phone | Email | Out-of-band | Notes |
|---|---|---|---|---|---|
| Security on-call | | | | | |
| CISO | | | | | |
| General Counsel | | | | | |
| Outside counsel (breach) | | | | | Retainer #: |
| DFIR retainer | | | | | SLA: |
| Cyber insurer breach hotline | | | | | Policy #: |
| CEO / executive sponsor | | | | | |
| Communications / PR | | | | | |
| HR | | | | | |
| IT / network / cloud leads | | | | | |
| Physical security | | | | | |
| OT / plant safety (if any) | | | | | |
| Bank fraud desk | | | | | Wire recall |
| FBI field office | | | | | [ic3.gov](https://www.ic3.gov/) |
| CISA | | 1-844-729-2472 | report@cisa.gov | | [cisa.gov/report](https://www.cisa.gov/report) |
| Regulators (list) | | | | | |
| Key vendors / MSP | | | | | |
| Data protection authority | | | | | |

## 12. Plan access, testing, and maintenance

- **Offline copy location:** `<WHERE>`. Verified on `<DATE>`.
- **Exercises:** tabletop `<dates>`, functional `<date>`. Record attendance, findings, fixes.
- **Review triggers:** after every SEV1 or SEV2, after major org or system changes, when laws change, and at least annually.
- **Metrics:** time to detect, time to declare, time to contain, time to notify, number of exercises, action items closed.

## Appendix A: Incident log (one per incident)

| Field | Value |
|---|---|
| Incident ID | |
| Declared (UTC) | |
| IC / Technical Lead / Scribe | |
| Severity (initial / current) | |
| Summary | |
| Playbook(s) used | |
| Privileged? (Y/N, who decided) | |

| Time (UTC) | Who | Action or decision | Evidence ref |
|---|---|---|---|
| | | | |

## Appendix B: Notification clock tracker

| Regime | Applies? (Legal) | Clock start event | Start time (UTC) | Deadline (UTC) | Draft by | Sent (UTC) | Sent by | Confirmation ref |
|---|---|---|---|---|---|---|---|---|
| GDPR Art. 33 | | | | | | | | |
| HIPAA | | | | | | | | |
| SEC 8-K 1.05 | | | | | | | | |
| State: `<>` | | | | | | | | |
| NYDFS | | | | | | | | |
| NIS2 | | | | | | | | |
| DORA | | | | | | | | |
| Insurer | | | | | | | | |
| Contract: `<>` | | | | | | | | |

## Appendix C: Chain of custody

| Item ID | Description | Source / serial | Collected by | Date/time (UTC) | Hash (type) | Stored at | Transfers (who, when, why) |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Appendix D: Status update template

```
Incident <ID>  Severity <SEVn>  Time <UTC>  IC <name>
Status:        <investigating | contained | eradicating | recovering | closed>
Known:         <facts only>
Unknown:       <open questions>
Business impact: <what is down, who is affected>
Actions since last update: <list>
Next actions / owners / ETAs: <list>
Decisions needed: <list>
Legal clocks running: <regime: deadline>
Next update at: <time>
```

## Appendix E: Document history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | | | Initial release |

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
