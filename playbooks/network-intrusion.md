# Network Intrusion (Lateral Movement, C2, Beaconing)
> Use this when you see an attacker moving between systems, command-and-control traffic, or regular beaconing, and you do not yet know the full footprint.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new. Related: [Active Directory and Entra compromise](active-directory-entra-compromise.md), [ransomware](ransomware.md), [data breach and exfiltration](data-breach-exfiltration.md).

## Signs you have this
- Admin logons (network logon type 3, RDP type 10) from workstations that do not normally administer anything.
- Remote service creation, remote scheduled tasks, or WMI/WinRM activity between workstations.
- Connections at regular intervals to one external host (beaconing), often with small, uniform packet sizes.
- DNS with long, random-looking subdomains or very high TXT query volume.
- Tunnels over legitimate protocols (ATT&CK [T1572](https://attack.mitre.org/techniques/T1572/)).
- Use of remote services such as SMB, RDP, SSH, WinRM ([T1021](https://attack.mitre.org/techniques/T1021/)).
- Credential dumping alerts, Kerberos ticket requests for many service accounts in a short period.

## First 60 minutes
1. Start the incident log and name the commander. Use out-of-band communication.
2. Identify the one or two hosts you know are involved. Do not touch them yet except to preserve volatile data.
3. Pull 30 days of network telemetry for those hosts: firewall, proxy, DNS, NetFlow, EDR network events.
4. Grab memory and live state from key hosts (process list, connections, logged-on sessions) via EDR live response.
5. List the accounts used. Check each across all authentication sources.
6. Find the earliest known attacker event, then work forward and backward.
7. Identify likely crown jewels (domain controllers, file servers, backups) and confirm they have no attacker activity. Prioritize them.
8. Decide containment timing. Aim for one coordinated action, not whack-a-mole.
9. Engage counsel, and your IR retainer if you have one.
10. Add logging if missing: packet capture at egress, DNS query logging.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Windows Security logs on DCs and servers | Logons (4624, 4625), explicit credential use (4648), Kerberos service tickets (4769), service installs (4697), share access (5140 share accessed, 5145 detailed file share) | `wevtutil epl Security out.evtx` or SIEM export | Roll over quickly on DCs |
| EDR / Sysmon | Process creation, network connections, DNS queries | EDR export or Sysmon operational log | Depends on config |
| Firewall and NetFlow | Beacon timing, destination, byte counts | Export flows; analyze interval regularity | Often 7 to 90 days |
| DNS logs | C2 domains, tunneling | Resolver query logs | Frequently disabled by default |
| Proxy logs | HTTP C2, user agents, uploads | Proxy export | Varies |
| Packet capture | Protocol-level evidence | `tcpdump -i <iface> -w cap.pcap host <ip>` on a host at a tap or SPAN port | Only from the time you start |
| Memory images | Implants, credentials, injected code | EDR or approved tool | Lost on reboot |

## Scope
- Which hosts talked to the C2 IPs or domains? Query every log source by IP and by domain.
- Which accounts authenticated to more than one new host in a short window?
- Which hosts show the same tool names, service names or file hashes?
- Is there a beacon pattern? Group flows by source, destination, and port, then compute the interval between connections. Low variance is suspicious.
- Does the attacker hold domain admin, or a cloud admin role?
- What was accessed or copied? Look at SMB file access, database queries, large uploads.
- Pivot examples: all 4624 logon type 3 events by one account; all hosts with 4697 service installs in the same hour; all DNS queries to new domains under one parent.

## Contain
- Plan the cut: block C2 at DNS and egress, isolate known hosts with EDR, disable compromised accounts and revoke sessions, all in one window.
- Restrict east-west traffic between workstations. Most workstations never need to talk to each other.
> **Warning:** A visible block on one beacon, or a reset of one account, tells a live operator you are there. They may switch implants, destroy evidence, or deploy ransomware.

> **Warning:** Rebooting hosts, clearing sessions before capture, and "quick cleaning" erase the footprints you need to scope.
- If the attacker is in a domain admin role, assume every domain-joined system and all domain secrets are suspect.

## Eradicate
- Remove implants, tools, persistence (tasks, services, WMI subscriptions, run keys, new accounts, rogue GPOs).
- Rebuild compromised servers and any host where admin credentials were exposed.
- Reset credentials in the right order: contain first, then privileged accounts, then service accounts, then users. For domain compromise, involve identity experts for `krbtgt` resets.
- Fix the entry point and any weaknesses used for movement (flat network, shared local admin passwords, exposed management ports).
- Scope again. If new hosts appear, loop to Contain.

## Recover
- Bring systems back after rebuild with fresh credentials and tight segmentation.
- Validation: no beacons to known indicators for at least 2 weeks, no new anomalies in admin logons, EDR on all systems, DC audit logs verified intact.
- Monitor: new service installs (4697), new members of privileged groups (4728 global, 4732 local), unusual Kerberos ticket volume, DNS to newly registered domains.
- Keep the added egress and DNS logging permanently if you can afford it.

## Notify
Confirm with counsel.
- Management, legal, insurer.
- If data was accessed, regulatory clocks may be running. See the [data breach playbook](data-breach-exfiltration.md) for the verified list (GDPR 72 hours, SEC 4 business days after materiality, HIPAA 60 days).
- Report to the FBI via [ic3.gov](https://www.ic3.gov/) and share indicators with your ISAC.

## Common mistakes
- Blocking the first C2 IP and calling it done.
- Resetting one account at a time over days.
- Not capturing network data until after containment.
- Ignoring admin tools (PsExec, RDP, PowerShell) because they are signed and "normal."
- Cleaning a domain controller instead of rebuilding.
- Missing a second C2 channel that was in place as a backup.

## References
- MITRE ATT&CK, [T1021 Remote Services](https://attack.mitre.org/techniques/T1021/), [T1572 Protocol Tunneling](https://attack.mitre.org/techniques/T1572/), [T1071.004 DNS](https://attack.mitre.org/techniques/T1071/004/)
- Microsoft Learn, [4648](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4648), [4769](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4769), [5140](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5140), [5145](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5145)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
