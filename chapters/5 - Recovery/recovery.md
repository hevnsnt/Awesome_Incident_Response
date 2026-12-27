# Recovery

The attacker is out, the holes are closed, and the business wants its systems back *yesterday*. Recovery is where incident response meets the loudest stakeholder pressure of the whole incident. Your job is to bring systems back **safely, in the right order, with proof they are clean, and with eyes on them afterward.**

Recovery is not "restore from backup and go home." It is the controlled return of systems to production, with validation at every step, because the most embarrassing way to end an incident is to restore the problem along with the server.

> **The phases loop.** Recovery is the last activity in the DAIR response loop, not the end of the road. Restored systems are the best place to catch what eradication missed. If monitoring fires on a recovered host, you drop back into scoping, containment and eradication. Tell leadership that before it happens, not after.

---

## Before you restore anything: the gate

Do not start recovery for a system until each of these is true for that system:

- [ ] **Eradication is complete for it.** Persistence removed or the system rebuilt, credentials reset, entry vector closed.
- [ ] **Evidence has been preserved.** Disk image, memory capture, logs. Restoring over a system overwrites evidence.
- [ ] **The system owner is on board** and available for testing.
- [ ] **Monitoring is ready.** EDR installed, logging verified, incident-specific detections active.
- [ ] **The restore source is trusted** (a clean image or a backup that predates the compromise and has been checked).
- [ ] **There is a rollback plan.**
- [ ] **Someone with authority has approved the timing.**

If you cannot tick all of them, the system waits. Say so politely and repeatedly.

---

## Step 1: Decide the order

Restoring in the wrong order is a classic way to turn a 2-day recovery into a 2-week one.

1. **Map dependencies.** What needs what? Applications need databases, databases need storage, everything needs DNS, authentication and the network.
2. **Foundation first.** Typically: network infrastructure, DNS/DHCP, identity (Active Directory, IdP, PKI), logging and security tooling, then business applications. If your security tooling is down, you are restoring blind.
3. **Prioritize by business criticality.** Your Business Impact Analysis and the continuity plan from [Preparation](../1%20-%20Preparation/preparation.md) should already rank systems. If they do not, ask the business owners, in a room, fast.
4. **Build the sequence** with the owners and document it. Include which systems can run in parallel.
5. **Write down the rollback** for each stage.

### Phased or coordinated?

| Approach | Use when | How it works |
|---|---|---|
| **Phased** | You have lingering doubt about eradication, limited capacity, or a large environment | Restore a small group first, monitor hard, then expand |
| **Coordinated** | Tightly coupled systems that cannot work half-restored | Restore dependent systems together in one planned window |

**If you have any doubt about eradication, go phased.** A canary group of 5 to 10 systems with enhanced monitoring is cheap insurance.

> ⚠️ **Resist the "turn everything on at once" demand.** It is the fastest way to find out your eradication was incomplete, simultaneously, in production, on a Monday. Present the leadership options with their risks, recommend off-hours restoration where feasible (easier to monitor, less user impact, easier rollback), and document the decision if they choose differently. The decision belongs to leadership. The record of your advice belongs to you.

---

## Step 2: Restore from a source you trust

### Backups

- **Check the date.** The backup must predate initial access. Your timeline from [Identification](../2%20-%20Identification/identification.md) and the investigation tells you the earliest known attacker activity. Add a safety margin, and remember the attacker may have been in longer than you found.
- **Test the restore in isolation** before reconnecting. Scan the restored data and system with current signatures and EDR.
- **Verify the backups themselves are intact.** Ransomware actors target backup servers, catalogs and snapshots for a reason. Confirm which backup copies were reachable with the compromised credentials.
- **Prefer immutable and offline copies** where they exist. This is the payoff for the work in Preparation.

### Rebuilds

- Build from a golden image or infrastructure-as-code you trust. Verify the integrity of the image, and the pipeline that produces it. If the attacker touched your CI/CD, the pipeline is not trusted until it has been reviewed.
- Patch to current **before** connecting to production networks.
- Apply your hardening baseline.
- Join to management, EDR, logging and vulnerability scanning before go-live.

### Data

The hard part is usually not the OS. It is the data created or changed since the last clean backup.

- Identify what was created after the backup point and who owns it.
- Recover user-created files and application data from newer sources **only after verifying they are free of attacker artifacts** (web shells, malicious macros, planted scripts, tampered configs).
- Agree with the business on an **acceptable data loss window** and document anything that is lost for good.

### Cloud recovery

- Check **snapshot and image creation dates** against the incident timeline before restoring an instance from one.
- **Audit IAM** before you relaunch: keys, tokens, service account credentials, role assignments and policies. Confirm MFA for all humans with cloud access.
- **Review infrastructure-as-code** and its version control history for unauthorized changes. A planted backdoor in a Terraform module redeploys itself on every apply.
- Rotate anything baked into images, user-data or environment variables.
- Consider **raising logging verbosity** (API activity, network flow, resource changes) for the monitoring period.

---

## Step 3: Validate each system

"It boots" is not validation. Run these checks, and write down the results. They are your defense when something unrelated breaks in 3 weeks and someone blames the incident.

**Security validation**

- [ ] Patches current; known vulnerabilities from the investigation remediated.
- [ ] No known IOCs (file hashes, registry keys, scheduled tasks, services, accounts) present.
- [ ] EDR healthy and reporting. Test by checking the console, not by trusting the installer log.
- [ ] Logs flowing to the SIEM or log platform.
- [ ] Credentials reset, secrets rotated, old keys deactivated.
- [ ] Configuration matches the hardening baseline. Unneeded services and ports closed.
- [ ] Privileged and local admin accounts reviewed.

**Functional validation**

- [ ] The application works for a realistic set of test transactions.
- [ ] Connections to databases and other dependencies work (including authentication for users **and** service accounts).
- [ ] Performance is normal.
- [ ] Backups of the restored system are configured and tested.

**Connectivity validation**

- [ ] Network paths to dependencies work, and **only** the paths that should.
- [ ] Containment controls that block this system are removed deliberately (see Step 6).

### Get owner acceptance

The system owner should confirm the system works for the business, and sign off in writing (an email or ticket comment counts). Record:

- what was tested, and by whom,
- known limitations or accepted issues,
- the owner's statement that it is ready for production.

This sign-off is your protection later. It marks the line between "problems the incident caused" and "problems that showed up afterward."

---

## Step 4: Turn on enhanced monitoring (before go-live)

Newly restored systems are your best tripwires. Attackers who were evicted often try the same door again.

**Logging**

- Windows: confirm process creation auditing with command line (event 4688), PowerShell script block logging (event 4104), and Sysmon if you use it.
- Linux: auditd rules for key files, privilege escalation and process execution, and syslog forwarding.
- Cloud: audit logs for all regions and accounts, including data events on sensitive storage.
- Forward everything off-host.

**Detections**

- Deploy the IOC- and TTP-based detections you built during containment and eradication, and **test that they fire** on the restored systems.
- Alert on re-use of the credentials, accounts, tools and infrastructure the attacker used.
- Watch for authentication to recovered systems from unusual places or at unusual times.
- Add alerts for changes to the persistence locations you found.

**Duration and ownership**

- Pick a monitoring period based on severity. Many teams use 30 days minimum for serious incidents, and extend it for anything involving domain compromise. Write the period down.
- Define what "abnormal" means on these systems.
- Name **who reads the alerts** and what they do when one fires. An alert nobody owns is decoration.

---

## Step 5: Execute the restoration

On the day:

1. **Brief everyone.** Owners, ops, help desk, SOC, comms. Who does what, in what order, and when.
2. **Name a recovery coordinator.** For multi-team incidents, one person tracks progress, calls the handoffs and keeps the sequence honest. It should not be the person doing the keyboard work.
3. **Restore in the agreed order.** Validate each system or phase before the next one. Do not skip validation because you are behind.
4. **Define handoff criteria** between restore, validate, owner acceptance and release to users.
5. **Watch hard** right after each stage. The first few hours reveal most problems.
6. **Log deviations.** If the plan changes, record what changed and why.
7. **Keep users informed** on a regular rhythm (see below).

### Communicating during recovery

The business is hurting, and the temptation is to promise dates. Do not.

- **Set a cadence** (for example every 2 hours during active restoration, then daily) and keep it **even when there is nothing new.** "No change since the last update; next update at 4 PM" is a perfectly good message.
- **Avoid hard restoration ETAs** you cannot control. Give ranges and the conditions they depend on.
- **Pre-write templates** for delays, partial restoration, and "users must take action" (for example "reset your password and re-enroll MFA"). The [Cheat Sheets chapter](../7%20-%20Cheat%20Sheets/index.md#communication-templates) has a starting point.
- **Use more than one channel.** If email and chat are among the systems still down, use text, a status page hosted elsewhere, a hotline, or a phone tree.
- **Translate for executives.** "Domain controllers are validated" means nothing to a CFO. "Payroll will be available once the database is cleared by the owner, which we expect after tomorrow's test" does.

---

## Step 6: Remove containment measures

Containment controls are temporary scaffolding. Leave them up and they become tomorrow's mysterious outage.

1. **Inventory every containment measure**: firewall rules, VLAN moves, DNS sinkholes, disabled accounts, blocked services, EDR isolation, conditional access policies, WAF rules, application control rules. Your containment log is the source. If you kept one, thank yourself.
2. **Remove them incrementally**, system by system, as each completes validation. Watch for side effects after each removal.
3. **Record each removal** with timestamp, who did it, and the outcome.
4. **Decide what stays.** Some measures deserve to become permanent: egress filtering, tighter conditional access, a segmentation change, an application allowlist. Move those into normal change management and give them owners.

> ⚠️ **Do not remove blocks on attacker infrastructure.** Block lists for C2 domains and IPs stay in place for as long as is reasonable. They cost nothing and tell you when something is still calling home.

---

## Step 7: Watch, and be ready to go back around

During the monitoring window:

- **Review alerts daily**, with named ownership.
- **Hunt**, don't just wait. Re-run IOC sweeps weekly. Look for the attacker's TTPs in the logs of recovered and neighboring systems.
- **Watch the accounts** that were compromised or reset. Failed logins with the old credentials, or successful logins from unexpected places, are red flags.
- **Check for re-infection vectors:** the phishing campaign that started it, the vulnerable service you patched. Keep an eye on whether people are still clicking it.
- **Re-validate periodically.** Persistence that was dormant can wake up weeks later.

**When to loop back:** any confirmed attacker activity on a recovered system, any new IOC, or any sign eradication was incomplete. Go back to scope, contain, eradicate. Do not quietly "just fix it." Treat it as part of the same incident, document it, and tell stakeholders. The sooner you say it, the less it looks like failure and the more it looks like process.

### When is recovery done?

Recovery is complete when **all** of these hold:

1. Every system in scope is either restored and validated, or deliberately retired.
2. Owners have signed off.
3. The monitoring period has ended with no confirmed attacker activity.
4. Temporary containment controls are removed or promoted to permanent changes.
5. Leadership has accepted any residual risk in writing.
6. Recovery data (timeline, effort, issues) has been captured and handed to [Lessons Learned](../6%20-%20Lessons%20Learned/lessonslearned.md).

---

## Special situations

### Ransomware recovery

Everything above, plus:

- **Do not rush to restore the encrypted systems from the same network that was breached.** Rebuild the environment foundation first: identity, network, security tooling.
- **Check the backups for the same compromise.** Actors often sit for weeks before detonating.
- **Law enforcement and counsel.** Report to law enforcement (in the US, CISA, the FBI, or [IC3](https://www.ic3.gov/)). Decisions about negotiation or payment involve legal, sanctions, insurance and board issues, and need qualified counsel. This guide will not make that call for you, and neither should a technical lead alone. Payment does not guarantee working decryption or that your data will not be leaked.
- **Expect data theft.** Many ransomware incidents involve exfiltration as well as encryption. Recovery of availability does not close the notification question. See [Cheat Sheets](../7%20-%20Cheat%20Sheets/index.md#communication-templates).
- Review the [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) for the response and recovery checklist.

### BEC and SaaS account compromise

Recovery here is mostly confirming the cleanup stuck: rules and forwarding gone, MFA methods reviewed, sessions revoked, delegates and OAuth apps reviewed, finance processes tightened (call-back verification for payment changes), and the affected users briefed. Then watch the mailboxes.

### Cloud environment rebuilds

Redeploy from reviewed IaC into clean accounts or projects where feasible, rather than patching a compromised account. Migrate data after verifying it. Keep the old environment isolated until forensics is done, then decommission it.

### Operational technology and safety systems

Restoring OT can have physical consequences. Coordinate with operations and safety engineers, test in isolation first, and follow vendor guidance. Do not apply IT recovery speed to a system that moves things in the physical world.

---

## Capture recovery metrics

While it is fresh, record:

- **Timeline per system:** restore started, validated, owner accepted, back in production.
- **Total recovery duration**, and where the time went (waiting on approvals, restore speed, validation, dependencies).
- **Estimates versus actuals** for what you told stakeholders.
- **Problems and fixes**, and procedures that did not match reality.
- **Effort:** staff hours, vendor hours and extra costs. Finance and the insurer will ask.
- **Data lost** and how it was handled.

This feeds the metrics in [Lessons Learned](../6%20-%20Lessons%20Learned/lessonslearned.md#metrics-worth-capturing) and the business case for the improvements that come out of it.

---

## Common recovery mistakes

- **Restoring before eradication is finished.** The attacker is still there. Now so is the server.
- **Restoring from a backup that contains the compromise.**
- **Skipping validation to hit a deadline.**
- **No owner acceptance**, then a 3-week debate about whose fault the next outage is.
- **No monitoring on the restored systems.** You cannot catch what you are not looking at.
- **Overpromising timelines**, losing credibility with every miss.
- **Removing containment controls all at once**, or leaving them forever.
- **Forgetting the data gap** between the last good backup and now.
- **Treating "back online" as "done."** The monitoring period is part of recovery.
- **Not handing off.** The recovery notes are the raw material for the lessons learned. If nobody wrote them down, you will rebuild them from memory.

---

## Quick reference: recover, in 1 page

| Step | Question | Done |
|---|---|---|
| 1 | Gate passed: eradication complete, evidence saved, owner ready, monitoring ready | ☐ |
| 2 | Dependency map and restoration order agreed | ☐ |
| 3 | Phased or coordinated chosen, with rollback plans | ☐ |
| 4 | Restore source verified (backup date, integrity, isolated test) | ☐ |
| 5 | Each system validated: security, functional, connectivity | ☐ |
| 6 | Owner acceptance signed off | ☐ |
| 7 | Enhanced logging and detections live and tested | ☐ |
| 8 | Communication cadence set; templates ready | ☐ |
| 9 | Containment controls inventoried and removed deliberately | ☐ |
| 10 | Monitoring period defined, with owners and loop-back triggers | ☐ |
| 11 | Recovery metrics and notes captured | ☐ |
| 12 | Residual risk accepted by leadership in writing | ☐ |

---

## References

- Joshua Wright, [*Dynamic Incident Response*](https://dynamicincidentresponse.com) (CC BY 4.0): Recover activity. The phased versus coordinated model, owner acceptance, containment removal and monitoring approach here are adapted from his framework and rewritten in my own words.
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [CISA Federal Government Cybersecurity Incident and Vulnerability Response Playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks)
- [FBI Internet Crime Complaint Center (IC3)](https://www.ic3.gov/)
- [Microsoft: Windows security event 4688, a new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
