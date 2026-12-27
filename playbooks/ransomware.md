# Ransomware
> Use this when files are encrypted, a ransom note appeared, or you have evidence of data theft plus an extortion demand.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new.

Ransomware is usually the last step of a longer intrusion. Encryption is when you found out, not when it started. Adapted from the ransomware chapter of *Dynamic Incident Response* by Joshua Wright ([dynamicincidentresponse.com](https://dynamicincidentresponse.com), CC BY 4.0). Related: [extortion without encryption](extortion-without-encryption.md), [data breach and exfiltration](data-breach-exfiltration.md), [Active Directory and Entra compromise](active-directory-entra-compromise.md).

## Signs you have this
- Files renamed with a new extension, or ransom notes (README-style text files) in many folders.
- Mass file modification and CPU or disk spikes on file servers, hypervisors and endpoints.
- Shadow copies or backups deleted (ATT&CK [T1490](https://attack.mitre.org/techniques/T1490/), Inhibit System Recovery).
- EDR or antivirus tampered with or disabled across many hosts at once.
- New remote access tools (RMM, RDP, VPN accounts) nobody in IT admits to. See [RMM abuse](rmm-abuse.md).
- A leak-site post, email or call from an extortion crew naming your data.
- Earlier warning signs: stealer-log alerts, odd admin logons at night, large outbound transfers to cloud storage.

## First 60 minutes
1. Open an incident channel, name an incident commander, and start a UTC-timestamped log of every action.
2. Do **not** power off affected machines yet. Memory may hold keys, and a reboot can destroy evidence or trigger more encryption at startup.
3. Isolate, do not shut down: use EDR network containment, disable the switch port, or unplug the cable. Encryption on a running host can continue locally, so decide per host.
4. Protect backups first. Check whether backup servers, repositories, and cloud buckets are reachable from the compromised network. Disconnect or lock them before the attacker gets there.
5. Assume domain compromise until proven otherwise. Identify where the attacker's credentials came from and which privileged accounts were used.
6. Copy one or two ransom notes and an encrypted sample file. Hash them and keep them off the network.
7. Check hypervisors. On ESXi, `esxcli vm process list` shows running VMs. Powering off a VM loses its memory.
8. Call legal counsel and your cyber insurer's breach hotline now. Many policies require their approved vendors, and attorney-directed work protects privilege.
9. Switch to out-of-band communications. The attacker may be reading your email and chat.
10. Stop anyone from negotiating, replying to the actor, or visiting the leak site from corporate networks.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Memory of live infected hosts | Running payload, keys, injected tools | EDR live response or a memory acquisition tool, before reboot | Gone at reboot |
| EDR telemetry | Process trees, tooling, first execution | Export or snapshot the console data | Often 30 days or less by default; export now |
| Domain controller Security logs | Logons (4624, 4625), explicit credentials (4648), service installs (4697), Security log cleared (1102) | `wevtutil epl Security C:\evidence\dc-security.evtx` | Small logs roll over in hours on busy DCs |
| VPN and firewall logs | Initial access, source IPs, data exfil volume | Export from the appliance or SIEM | Appliances keep little locally |
| Backup logs and catalog | Deletion of restore points, who did it | Backup console audit log | May be wiped by the actor |
| Ransom note and encrypted samples | Family identification, contact details | Copy to evidence storage, hash with SHA-256 | None |
| Cloud audit logs | Data staging, new mailbox rules, OAuth grants | Entra ID, Microsoft 365 audit, AWS CloudTrail exports | Varies by license and plan |

## Scope
- Which hosts, shares, hypervisors and cloud tenants show encryption? Which show only attacker presence?
- When was the earliest attacker activity? Pivot backward from the first encrypted file to the first suspicious logon.
- Which accounts did the attacker use? Search for them across every log source.
- Was data stolen? Look for large transfers, archive tools (7-Zip, rar), and sync tools such as rclone in process creation logs, then follow the [data breach playbook](data-breach-exfiltration.md).
- Pivot examples: all hosts with the same installed service name (4697); all logons from the same external IP; all hosts where the same scheduled task (4698) appeared.
- Check whether the attacker still has a path you have not seen (RMM tools, a second VPN account, a cloud app registration).

## Contain
- Block attacker IPs and domains at the firewall and proxy.
- Disable, then reset, compromised accounts. Reset `krbtgt` twice only after you understand the scope, and with identity engineers present.
- Segment: cut off server VLANs, backup networks and management interfaces (iLO, iDRAC, hypervisor consoles).
> **Warning:** Mass password resets and visible blocking can push the attacker to detonate early. Prepare one coordinated window.

> **Warning:** Reimaging, rebooting, or "cleaning" before imaging destroys the only copy of the payload and logs.

## Eradicate
- Remove persistence: new accounts, scheduled tasks, services, GPO changes, RMM agents, remote access tools.
- Rebuild domain controllers and any host with attacker admin access from known-good media. Do not clean them in place.
- Rotate all credentials that were on affected systems: domain, service, local admin, API keys, VPN pre-shared keys.
- Close the entry vector: patch the VPN, enforce MFA, remove exposed RDP.
- Run another scoping pass. If you find new hosts, loop back to Contain.

## Recover
- Restore from backups you verified are clean. Scan restored data in an isolated network before reconnecting. Backups taken during dwell time may contain the attacker's tooling.
- Rebuild in tiers: identity first, then core infrastructure, then business applications.
- Validation: no attacker accounts or persistence found, EDR on 100% of restored hosts, offline backup restore tested, entry point fixed.
- Monitor for at least several weeks with raised alerting: new admin accounts, RMM installs, anomalous logons, outbound transfers, and any use of the old credentials.
- Decryptors from a paid ransom are slow and unreliable. Plan recovery as if you will not get one.

## Notify
Confirm every item with counsel before acting.
- Law enforcement: report to the FBI ([ic3.gov](https://www.ic3.gov/)) and CISA via [StopRansomware](https://www.cisa.gov/stopransomware).
- Insurer: immediately, per policy.
- Paying a ransom: OFAC has stated that payments to sanctioned parties can create sanctions liability. See the [OFAC advisory](https://ofac.treasury.gov/media/912981/download?inline). Check with counsel before any contact or payment.
- Public companies: SEC Form 8-K Item 1.05 is due 4 business days after you determine the incident is material ([SEC final rule](https://www.sec.gov/rules/final/2023/33-11216.pdf)).
- Personal data of EU residents: GDPR Article 33 requires notice to the authority within 72 hours of becoming aware, where feasible ([text](https://gdpr-info.eu/art-33-gdpr/)).
- HIPAA covered entities: without unreasonable delay and no later than 60 days ([HHS](https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html)).
- US critical infrastructure: CIRCIA reporting rules were still in rulemaking on the CISA FAQ page when checked. Confirm current status with counsel.
- State breach laws, contracts and customer agreements often have their own clocks.

## Common mistakes
- Rebooting or reimaging before collecting memory and logs.
- Restoring before finding out how the actor got in, then getting hit again.
- Trusting backups without checking for the attacker's footprint in them.
- Resetting passwords on a domain the attacker still controls.
- Using the compromised email or chat to coordinate.
- Declaring victory after encryption stops. Extortion over stolen data continues.
- Skipping the lessons-learned review.

## References
- CISA, [#StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- CISA, [StopRansomware](https://www.cisa.gov/stopransomware)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- MITRE ATT&CK, [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
