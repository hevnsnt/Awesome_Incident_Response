# Physical Security Incident

> Use this playbook when someone gets, or tries to get, physical access to your facilities, equipment, or people: break-ins, tailgating, rogue devices on the network, tampered hardware, stolen equipment, and bad actors in server rooms or labs.

People's safety comes first. Never send staff to "check on" a possible intruder. Security and police handle the people; you handle the digital consequences. For rogue network gear, see also [wireless and rogue devices](wireless-and-rogue-devices.md).

## Signs you have this

- Forced entry, propped doors, broken locks, or missing equipment.
- Badge alerts: a badge used in two places at once, used by a terminated employee, or used at odd hours; doors held open.
- Unknown people in secure areas, or a visitor who wandered off their escort.
- An unknown device plugged into a network port, a USB port, a keyboard cable, or a printer: small boxes, USB sticks, wireless dongles, keyloggers.
- A new device on a switch port, a rogue access point, or an 802.1X violation.
- Tampered ATM, kiosk, point-of-sale terminal, or card reader.
- Dumpster-diving evidence: documents or drives missing from disposal.
- Cameras or access control systems offline, or gaps in their logs.
- Surveillance of staff, or threats made in person.

## First 60 minutes

1. **Safety first.** If anyone is in danger or an intruder may still be on site, call emergency services and building security. Do not confront anyone.
2. **Secure the scene.** Keep people away. Do not touch or unplug suspect devices. Photograph them in place, with a scale and the time.
3. **Start a log and a chain of custody form** before anyone handles any item.
4. **Preserve access and video data.** Ask security to export access control logs and CCTV for the window now. Many systems overwrite quickly; confirm the real retention.
5. **Identify what the person could have touched:** racks, workstations, network jacks, printers, paper files, meeting rooms, keys, badge stock.
6. **List what is missing** (assets, badges, keys, documents, drives). Match to asset inventory and serial numbers.
7. **Hunt for rogue network devices.** Compare active switch ports and MAC address tables against your inventory. On Cisco IOS, `show mac address-table` lists learned MAC addresses per port; other vendors have an equivalent.
8. **Check logical access for any stolen badge, key, token, or device** using the [lost or stolen device playbook](lost-stolen-device-and-mobile.md).
9. **Inform legal and HR** if staff, contractors, or visitors are involved.
10. **Decide whether to involve law enforcement** with counsel. Make the report quickly if there was a crime.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| CCTV | Who, where, when, what they carried | Export native format plus a player and hash; note camera clock offset | Overwrite cycles can be days. Export first. |
| Access control (badge) logs | Door events, denials, badge IDs | Export from the badge system, include admin audit log for changes | Admin changes (badge cloned or reactivated) matter. |
| Visitor management | Names, hosts, times, ID checked | Reception system or paper log | Paper logs get discarded. |
| Network switch and NAC logs | New MACs, port up/down, 802.1X failures | Switch and NAC logs, MAC address tables | Tables change quickly. Capture them. |
| DHCP, DNS, firewall | What the rogue device did | DHCP leases, DNS and proxy logs by IP | Short retention. |
| Physical items | Rogue device, tools, dropped USB | Bag, tag, photograph, seal; chain of custody; do not plug in | Handling changes forensic value. |
| Endpoint logs | USB insertion and keystroke injection | Windows Security event 6416 (needs the Audit PNP Activity policy); EDR USB events | Local logs roll over. |
| Witness statements | Descriptions, behavior, pretext | Written statements soon after | Memory fades. |

## Scope

- **Who got in, how, and where did they go?** Reconstruct the path from badge, video, and witnesses.
- **What did they touch, remove, or plug in?**
- **Was it targeted at a system, a person, or a document?**
- **Did they leave something behind?** A device with network access can sit there for weeks.
- **Is there an insider component?** A cloned badge, a held door, a friendly employee.
- **Did they get credentials,** by shoulder surfing, from sticky notes, from unlocked screens, or via a keylogger?
- **Other sites:** the same person or pretext at other offices, a data center, or a partner's building.

Pivots: for any rogue device, find its MAC address and trace it through switch logs and DHCP; for a keylogger or injected USB, look for the user sessions on that workstation after the time of insertion; for badge use, search all badge IDs for similar patterns.

## Contain

> **Warning:** Do not power off or unplug a suspect device until it is photographed, documented, and you have decided how to capture it. Powering off loses volatile state and may trigger tamper responses. If it is live and harmful, shut down the switch port or move it to a quarantine VLAN instead of pulling the cable, and keep the device powered.

- Disable stolen, cloned, or suspiciously used badges and keys. Suspend rather than delete, so the audit log stays.
- Re-key or re-code locks where keys were lost.
- Reset passwords and tokens for any user whose workstation was tampered with or whose credentials were visible.
- Increase patrols, require escorts, and brief staff on challenge procedures.
- If an employee who may be involved used a badge, coordinate with HR and legal before disabling it, so you do not tip off an insider. See [insider threat](insider-threat.md).
- Replace tampered hardware. Do not trust a device you cannot verify.

## Eradicate

- Remove rogue devices and tampered equipment after evidence capture.
- Reimage or replace systems that had unmonitored physical access (workstations, kiosks, printers with storage).
- Review firmware and configuration on network gear in the affected area.
- Sweep for additional devices: unused ports, ceiling spaces, conference rooms, under desks.
- Fix the access control gap: door hardware, mantraps, badge reader tamper alarms, escort rules.

## Recover

- Restore access control and camera operation, and confirm time sync across systems.
- **Validation:** all ports and devices match inventory; no unknown MACs on sensitive VLANs; badges and keys reconciled against the issue list; tampered systems rebuilt; CCTV and access logs working with confirmed retention.
- **Monitoring:** alert on new MAC addresses in sensitive areas, badge anomalies, and door-held alarms; enable port security or NAC where possible; repeat a physical walk-through in 2 weeks.
- Run a short drill with staff on tailgating and challenge procedures.

## Notify

Confirm with counsel.

- **Police:** report burglary, theft, trespass, and threats.
- **Landlord, building management, security vendor:** they may hold footage and logs.
- **Insurers:** per policy; property and cyber policies may both apply.
- **Data breach laws:** if personal data was accessed or taken (paper files, drives, unlocked workstation data), the usual clocks apply: GDPR 72 hours after awareness unless unlikely to result in a risk ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)); HIPAA 60 calendar days after discovery ([45 CFR 164.404](https://www.ecfr.gov/current/title-45/section-164.404)); California 30 calendar days; New York 30 days; Texas 60 days.
- **Regulated physical sites** (for example chemical facilities, nuclear, airports, pipelines) can have separate reporting duties. Ask your compliance team.
- **SEC 8-K Item 1.05:** only if the cybersecurity incident is material; 4 business days after determination.
- **CIRCIA:** not in effect. Voluntary reporting to [CISA](https://www.cisa.gov/report) is available.

## Common mistakes

- Plugging a found USB drive into a workstation "to see what it is."
- Unplugging a rogue device and losing memory and logs.
- Waiting days to ask for CCTV, when the system overwrites in less time.
- Forgetting that a badge system's admin log can show who cloned or reactivated a badge.
- Treating it as "just theft" and not checking for logical access from stolen items.
- Telling the whole office, which tips off an insider.
- Not documenting chain of custody for items that may be evidence.

## References

- [CISA: Physical Security](https://www.cisa.gov/topics/physical-security)
- [MITRE ATT&CK: Hardware Additions (T1200)](https://attack.mitre.org/techniques/T1200/)
- [MITRE ATT&CK: Replication Through Removable Media (T1091)](https://attack.mitre.org/techniques/T1091/)
- [Microsoft: 6416(S) A new external device was recognized](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-6416)
- Related: [Insider threat](insider-threat.md), [Lost or stolen device](lost-stolen-device-and-mobile.md)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
