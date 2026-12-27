# Data Breach and Exfiltration

> Use this playbook when you have evidence, or a credible claim, that someone copied data out of your environment: cloud storage, SaaS, databases, file shares, mailboxes. Start here even if you do not yet know what data it was.

Phases loop. You scope, contain, and eradicate, then new evidence shows a second bucket or account and you go around again. Do not wait for a final answer before you think about the legal clock (see [Notify](#notify)).

## Signs you have this

- Outbound spikes in proxy, firewall, NetFlow, or cloud egress data, especially to storage you do not use (personal cloud storage, file-sharing sites, `rclone` or MEGA style traffic).
- Bulk downloads in SaaS: hundreds of `FileDownloaded` or `FileSyncDownloadedFull` events from one account in Microsoft 365, mass export from a CRM, mass `GetObject` calls on S3.
- Archive creation on servers or workstations (`.zip`, `.7z`, `.rar`, `.tar.gz`) in odd directories, followed by outbound traffic.
- Database dumps, new read-only replicas, or snapshots shared to an unknown account.
- A third party tells you: a researcher, a customer phished with their own data, a regulator, law enforcement, or a leak site listing.
- An extortion email with sample data. If that is the main event, also open [Extortion without encryption](extortion-without-encryption.md).

## First 60 minutes

1. **Declare an incident and open a log:** who, what, when, source of the report. Use UTC. Log every action.
2. **Loop in legal now.** Ask whether the investigation should run under privilege (forensic firm engaged through counsel) before anyone writes "data stolen" in chat or email.
3. **Freeze evidence that expires.** Export logs that roll over: cloud audit, proxy, VPN, SaaS audit. Check retention per source (table below).
4. **Name the suspected path** (account, host, API key, or service). Write your hypothesis down, then try to break it.
5. **List what that identity could reach:** shares, buckets, databases, mailboxes, SaaS apps. This is maximum exposure, not confirmed loss.
6. **Check whether access is still live:** sessions, tokens, keys. Do not revoke until evidence is captured and a plan is agreed; see [Contain](#contain).
7. **Pull your data map.** Which of those systems hold regulated data (personal, health, payment, trade secrets, contract data)? With no data map, ask the system owners and write down the answers.
8. **Start a notification clock tracker:** regime, "aware" time, "determination" time. See [Notify](#notify).
9. **Brief the incident commander and legal:** what we know, what we do not, next check-in time.
10. **Preserve, then contain.** Image or snapshot suspect hosts and cloud volumes before wiping anything.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Microsoft 365 unified audit log | File downloads, sync downloads, sharing, mailbox access | Purview audit search, or `Search-UnifiedAuditLog -Operations FileDownloaded,FileSyncDownloadedFull -UserIds <upn> -StartDate <d> -EndDate <d> -ResultSize 5000` | Retention depends on license and policy. Export early. |
| Exchange `MailItemsAccessed` | Which mail items an attacker touched | Audit search for `MailItemsAccessed`; see Microsoft's [investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts) guide | Check your audit tier. Throttling is a signal itself. |
| AWS CloudTrail S3 data events | Per-object `GetObject` by principal and IP | CloudTrail Lake or Athena over the trail bucket | Data events are **not on by default**. If they were off, you cannot prove what was read; S3 server access logs may fill the gap if they were on. |
| GCP / Azure storage logs | Object reads | GCP Data Access audit logs; Azure Storage diagnostic logs | Data access logging is often off. Check before promising an answer. |
| Proxy, firewall, NetFlow, DNS | Bytes out, destinations, timing | SIEM or appliance export | Appliance buffers can be short. Pull now. |
| EDR telemetry | Archive tools, staging directories, outbound processes | EDR console. Example Defender hunt: `DeviceFileEvents \| where FileName endswith ".zip" or FileName endswith ".7z"` joined with `DeviceNetworkEvents` on `DeviceId` | EDR stores a limited window. |
| Database audit logs | Queries, exports, bulk reads | DB native audit, cloud DB logs | Often disabled or short. |
| Identity provider logs | Logins, token grants, new MFA devices, OAuth consents | Entra sign-in and audit logs; Okta System Log | Usually 30 days or less on lower tiers. |
| Affected host disk and memory | Staging tools, tooling, scripts | Memory capture, then disk image, per your forensic procedure | Memory is gone on reboot. |

## Scope

Answer these in order. Keep a table of confirmed, suspected, and ruled out.

- **How did they get in?** Phished credentials, stolen token, exposed key, vulnerable internet-facing app, insider, vendor.
- **What did they access versus take?** Access logs prove access. Only egress or download logs prove copying. Say which you have.
- **Which records, which people, which jurisdictions?** You need counts and residency by state or country for notification.
- **What fields?** Names alone are different from names plus SSNs, health data, or credentials.
- **Was the data encrypted, and was the key reachable?** Many laws and HHS guidance exempt properly encrypted data only if the key was not also compromised.
- **Did they copy it more than once?** Look for second staging hosts and cloud accounts.
- **Is the data public?** Search leak sites, paste sites, and code repos (a threat-intel vendor can help).

Pivots: search every attacker IP, user agent, token ID, and session ID across all log sources. Search for the same archive filename or size on other hosts. Review what the compromised identity did in the 7 days **before** the first alert.

## Contain

> **Warning:** Capture before you cut. Revoking a session or killing a process can end your view of the attacker and destroy memory evidence. An attacker with several footholds will notice a partial reset and move or burn the rest, so prepare full containment (accounts, tokens, keys, network blocks) and execute it together.

- Disable or reset the compromised identity, revoke refresh tokens and sessions (Entra: `Revoke-MgUserSignInSession`; Okta: clear user sessions); rotate API keys and secrets the identity could read.
- Remove public or cross-account sharing on exposed storage. Copy the policy first.
- Block exfiltration destinations at proxy, firewall, and DNS. Block, do not just alert.
- Isolate staging hosts with EDR network isolation, not power-off, which loses memory.
- If a third party leaked the data, ask them in writing to stop sharing and preserve logs.

## Eradicate

- Remove persistence found during scoping: new accounts, OAuth app consents, forwarding rules, scheduled tasks, cloud IAM users, access keys.
- Rotate every credential the attacker could have read, not just the one they used. Config files, CI variables, and password vaults count.
- Fix the entry point (patch, close the exposure, require phishing-resistant MFA).
- Re-sweep for your indicators after the fix. If they return, you missed something; loop back to scope.

## Recover

- Restore sharing and access with a least-privilege review, not the old too-open configuration.
- Turn on the logs you wished you had (S3 data events, DB audit, mailbox audit tier).
- **Validation:** no attacker IPs or tokens in logs for at least 2 full business cycles (define it and write it down); egress baselines normal; all rotated credentials confirmed rotated; detections for the original technique tested.
- **Monitoring:** watch for the stolen data surfacing (leak sites, credential stuffing against your users, phishing that uses the stolen data).

## Notify

Confirm every item with counsel. Clocks start on different triggers: "aware," "discovery," or "determination of materiality."

| Regime | Deadline (status checked December 27, 2026) |
|---|---|
| GDPR Art. 33 | Supervisory authority within 72 hours of becoming aware, unless unlikely to result in a risk. Late notice needs reasons. Processors tell controllers without undue delay. [Art. 33](https://gdpr-info.eu/art-33-gdpr/). The Digital Omnibus proposal (96 hours, high-risk only) is **not law**: Parliament had not voted as of mid-December 2026. |
| HIPAA | Individuals without unreasonable delay, no later than 60 calendar days after discovery. HHS at the same time for 500 or more individuals; for fewer than 500, within 60 days after the end of the calendar year. [45 CFR 164 Subpart D](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D) |
| SEC Form 8-K Item 1.05 | Within 4 business days of determining the incident is material. The determination must be made without unreasonable delay. [SEC](https://www.sec.gov/corpfin/cybersecurity) |
| US states | Varies. California: 30 calendar days to residents, and AG sample notice within 15 calendar days after notifying more than 500 residents ([Civ. Code 1798.82](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.82.)). Texas: 60 days, AG within 30 days for 250 or more residents ([BC 521.053](https://statutes.capitol.texas.gov/docs/BC/htm/BC.521.htm)). New York: within 30 days of discovery ([GBL 899-aa](https://www.nysenate.gov/legislation/laws/GBS/899-AA)). 50 states differ; use counsel's matrix. |
| NIS2 / DORA | Essential and important entities, and financial entities, have their own 24 hour and 4 hour clocks. See the [IRP template](../templates/incident-response-plan.md) notification table. |
| CIRCIA | Not in force. CISA says reporting is not required until the final rule takes effect and encourages voluntary reports. |

Also consider: card brands and your acquirer (contract), customers (contract), insurers (policy notice terms are often short), law enforcement (FBI, local), and your regulators.

## Common mistakes

- Saying "no evidence of exfiltration" when the truth is "we had no logging that could show it."
- Starting the clock at "confirmed" instead of "aware" or "discovery."
- Resetting one account and declaring victory.
- Wiping the staging host before imaging it.
- Writing speculation about scope in email or chat outside privilege.
- Notifying one country's regulator and forgetting the others where affected people live.

## References

- [Microsoft: Use MailItemsAccessed to investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts)
- [Microsoft: Audit log activities](https://learn.microsoft.com/en-us/purview/audit-log-activities)
- [AWS: Identifying S3 object access with CloudTrail](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-request-identification.html)
- [MITRE ATT&CK: Exfiltration (TA0010)](https://attack.mitre.org/tactics/TA0010/)
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Scoping approach adapted from Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
