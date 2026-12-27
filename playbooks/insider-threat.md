# Insider Threat

> Use this playbook when an employee, contractor, or other trusted person may be stealing data, sabotaging systems, committing fraud, or helping an outsider. It also covers negligent insiders who cause a breach by accident.

The people problem comes first. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0). This is not a purely technical investigation. HR, legal, and often physical security are on the team from minute one, and the list of people who know about it should be small.

## Signs you have this

- Bulk downloads or copies shortly before resignation, a poor review, a layoff, or a disciplinary action.
- Access to data or systems unrelated to the person's job. Check first whether an outsider is using the person's account ([account takeover](account-takeover.md)).
- Use of USB storage, personal cloud storage, personal email, or print jobs that spike.
- New mailbox forwarding rules to external addresses, or large attachments sent to personal accounts.
- Logins at unusual hours or from unusual places, or credential sharing.
- Disabling or tampering with security tools, deleting logs or backups.
- A tip from a coworker, a hotline report, a customer complaint, a competitor that suddenly knows your pricing.
- Unexplained financial anomalies, vendor payments, or expense patterns.

## First 60 minutes

1. **Restrict knowledge.** Start a need-to-know list: incident commander, legal, HR, one or two investigators. Do not discuss in team channels. Do not tell the subject's manager unless HR and legal decide to.
2. **Ask legal what you are allowed to look at.** Monitoring rules, privacy law, works councils, and employment agreements differ by country and state. Do not search personal devices or accounts without counsel's approval.
3. **Check the policy basis.** Acceptable use policy, monitoring notice, and signed agreements decide what evidence is usable.
4. **Preserve before anything changes.** Issue a legal hold. Snapshot mailbox and cloud accounts. Do not let IT reimage or reissue the person's laptop.
5. **Pull the logs** listed below for the last 90 days, or as far back as you can go.
6. **Establish intent signals vs. facts.** A download is a fact. "Stealing" is a conclusion. Keep them separate in your notes.
7. **Decide covert or overt.** Covert monitoring buys time to understand scope; overt action stops ongoing damage. Counsel and HR decide together.
8. **Plan the exit sequence** if termination or suspension is likely (see Contain).
9. **Check for accomplices:** a second insider, an outside party, or a competitor.
10. **Brief executives** on the minimum: what is known, what is being done, and what not to say.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Microsoft 365 audit log | File downloads, sharing, mail forwarding, mailbox access | Purview audit search; `Search-UnifiedAuditLog -UserIds <upn> -Operations FileDownloaded,FileSyncDownloadedFull,New-InboxRule` | Plan retention varies. Export now. |
| Email and DLP | Attachments sent externally, policy hits | Mail trace, DLP alerts | Mail trace windows are limited. |
| Endpoint (EDR, event logs) | USB connections, archive tools, uploads | Windows event 6416 ("a new external device was recognized") if Audit PNP Activity is on; Defender for Endpoint `DeviceEvents` with `ActionType == "UsbDriveMounted"`; EDR file and network events | Local logs roll over. Collect before reimage. |
| Proxy / CASB / DNS | Uploads to personal storage, webmail, code sites | Proxy logs by user and category | Often 30 to 90 days. |
| VPN and IdP | Login times, locations, devices | Entra sign-in logs, Okta System Log, VPN logs | Short on lower tiers. |
| Code and cloud repos | Cloning, forks, exports, secret access | Git hosting audit log, cloud audit trails | Check plan limits. |
| Print, badge, CCTV | Physical copying, after-hours entry | Print server, access control system, security | CCTV may overwrite quickly. Ask now. |
| Device forensic image | Deleted files, USB history, cloud sync artifacts | Forensic image by a trained examiner, chain of custody form | Do not power on and browse. |
| HR file | Performance, conflicts, notice dates | HR, via counsel | Handle as confidential. |

## Scope

- What data, how much, how sensitive? Map it to regulated classes.
- Where did it go: USB, personal email, cloud storage, printer, a phone photo?
- Over what period? Is this one weekend or six months?
- Who else had the same access and did anything similar?
- Did the person use another employee's credentials, shared accounts, or service accounts?
- Did they plant anything: logic bombs, backdoors, extra admin accounts, scheduled jobs, personal tokens?
- Was an outsider involved, such as a competitor, a recruiter, or a threat actor who bribed or coerced them?

Pivots: take each destination (personal email address, cloud account, domain) and search all users for contact with it. Compare the subject's access pattern to peers in the same role to separate normal from unusual.

## Contain

> **Warning:** Do not confront the subject or lock the account early, unless the activity is causing immediate harm (live sabotage, ongoing exfiltration of crown jewels). Early lockout tips off the person, who may delete evidence or take the rest.
- If you must act now, do the smallest thing that stops harm and capture evidence first.
- Prepare a **single, coordinated cutover** for the HR meeting: disable the account, revoke sessions and refresh tokens (`Revoke-MgUserSignInSession` in Entra, clear sessions in Okta), remove VPN access, disable badge, rotate shared credentials and API keys the person knew, remove from distribution lists and group chats, recover devices.
- For a corporate laptop, secure it physically and image before use. Remote wipe destroys evidence; do not wipe until forensics says so.
- For a personal device with company data (BYOD), use selective wipe through MDM only with counsel's approval.
- Transfer ownership of the person's cloud files, mailbox, and repos to a custodian before deleting accounts.

## Eradicate

- Remove backdoors, extra accounts, personal tokens, OAuth app grants ([SaaS and OAuth abuse](saas-oauth-abuse.md)), and forwarding rules you found.
- Rotate secrets the person could access. Assume they wrote some down.
- Review contractors and third parties the person managed.
- Tighten the process gap that allowed it: off-boarding timing, excessive access, no DLP on a sensitive store.

## Recover

- Restore any sabotaged data or systems from known-good backups; verify integrity before use.
- **Validation:** all access for the subject revoked and tested; no new or unexplained admin accounts; backups and logs intact; sensitive data stores show no further unusual access.
- **Monitoring:** watch for the stolen data in the wild, for contact from the person's new employer or associates, and for the same pattern in other employees. Review off-boarding logs for the next quarter.
- Document the case for any legal action. Keep chain of custody tight.

## Notify

Confirm with counsel before telling anyone. Employment law, whistleblower protections, and privacy law can all apply. Do not treat a person as an "insider threat" if they may have been reporting wrongdoing; counsel should review for protected activity before any action.

- **Law enforcement:** for theft of trade secrets, fraud, or sabotage, counsel decides on a report to the FBI or local police.
- **Data breach laws:** if personal data was taken or improperly accessed, the same deadlines apply as in the [data breach playbook](data-breach-exfiltration.md): for example GDPR 72 hours after awareness, HIPAA 60 calendar days after discovery, California 30 calendar days. Note that for HIPAA, an employee's unauthorized access can itself be a reportable breach.
- **SEC 8-K Item 1.05:** only if material, within 4 business days of that determination.
- **Customers, partners, insurers:** per contract and policy.
- **Employees:** a short, neutral message prepared by HR and legal. No names.

## Common mistakes

- Letting the subject's manager, or IT staff who are friends with the person, hear about it.
- Reimaging the laptop "to get it back in service."
- Searching personal accounts or devices without legal approval.
- Treating correlation (downloaded files, left company) as proof of intent.
- Cutting access before HR is ready, or after the exit meeting instead of during it.
- Skipping the review of peers with the same access.
- Forgetting service accounts, shared passwords, and personal API tokens.

## References

- [CISA: Insider Threat Mitigation](https://www.cisa.gov/topics/physical-security/insider-threat-mitigation)
- [Microsoft: Audit log activities](https://learn.microsoft.com/en-us/purview/audit-log-activities)
- [Microsoft: 6416(S) A new external device was recognized](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-6416)
- [Microsoft: Revoke-MgUserSignInSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession?view=graph-powershell-1.0)
- [MITRE Insider Threat Matrix (community)](https://insiderthreatmatrix.org/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)
- Related: [Data breach and exfiltration](data-breach-exfiltration.md), [Account takeover](account-takeover.md), [Leaked secrets and CI/CD](leaked-secrets-and-cicd.md), [Physical security](physical-security.md)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
