# OT and ICS Incident

> Use this playbook when an incident touches operational technology: industrial control systems, SCADA, PLCs, building management, medical devices on a plant network, or any system that moves, heats, pumps, or switches something physical.

**Safety is the mission.** In OT you protect people, the environment, and the process first, availability second, and confidentiality a distant third. Standard IT reflexes such as "isolate everything" and "scan the network" can cause the outage you were trying to prevent.

Phases still loop here (scope, contain, eradicate, repeat), but every step needs an engineer in the room. This playbook adapts the OT chapter of Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0) and public CISA and NIST guidance.

## Signs you have this

- Operators report odd behavior: setpoints changing, screens frozen, commands that do not match actions, alarms nobody can explain.
- HMI or engineering workstation compromise: ransomware note, remote access tool, unknown software.
- Unexpected logins or traffic through the IT/OT boundary, jump hosts, or remote access gateways.
- Unauthorized changes to PLC logic, firmware, or configuration; engineering software connecting at odd times.
- A new device on the control network, or a modem, cellular router, or wireless access point nobody installed.
- IT ransomware that crosses into OT, or an IT outage that forces a plant shutdown as a precaution.
- Exposed OT devices found on internet scans, with signs of tampering.
- Safety system trips or bypass changes without an operations record.

## First 60 minutes

1. **Notify operations leadership and the plant safety lead.** They decide the safe state of the process. Security does not make this call alone.
2. **Put an engineer who knows the process next to the responder.** Every action is cleared against "what does this do to the process?"
3. **Establish manual operation readiness.** Can operators run in manual or fall back to local control? Who is on shift, and what is the stop condition?
4. **Do not scan, ping sweep, or run active tools on the control network** unless engineering has approved that exact action. Fragile devices can crash.
5. **Capture what is cheap and passive first:** network taps and SPAN data, historian, firewall logs at the IT/OT boundary, jump host logs, EDR logs from Windows-based assets.
6. **Define the scope boundary:** is this IT-only with OT at risk, or confirmed in OT?
7. **Lock down the IT/OT pathway** only in a way that operations has approved: disabling remote access for vendors, tightening conduits, pausing file transfers.
8. **Preserve controller state.** Before changes, record PLC program versions and checksums, and take read-only backups using vendor-approved procedures.
9. **Contact the OT vendor or integrator** for support and known advisories. Check [CISA ICS advisories](https://www.cisa.gov/news-events/ics-advisories) for the models you run.
10. **Report** per the Notify section. Do not delay safety actions for paperwork, and do not delay reporting for a perfect picture.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Network traffic at the IT/OT boundary and key control segments | Who talked to controllers, protocol commands, writes | Passive taps, SPAN ports, or existing OT monitoring | Without prior capture you have little. Start collecting now. |
| Firewall and conduit logs | Allowed and blocked connections | Export from the DMZ firewalls | Often short. |
| Jump host and remote access logs | Vendor and employee remote sessions | Jump host event logs, session recordings, VPN logs | Check session recording is on. |
| Historian | Process values, setpoints, alarms over time | Read-only export | Historian compression can hide short events. |
| PLC and controller project files | Logic, configuration, firmware version | Vendor tool, read-only upload, compare with last known good | Do not push anything to the device. Know what "read-only" means for that vendor. |
| Windows-based OT assets (HMI, engineering workstation, servers) | Malware, accounts, software | EDR or forensic images when safe to do so; event logs | Do not reboot a running HMI without operations approval. |
| Operator logs and shift notes | What operators saw and did | Interview, paper or electronic logs | Memory fades. Interview in the first day. |
| Safety system records | Trips, bypass states, demand events | Safety system event logs | Handle under safety procedures. |
| Asset inventory and network diagrams | What is supposed to be there | OT engineering | Often out of date. Mark gaps. |

## Scope

- **Is the process affected right now?** Product quality, safety limits, environmental release, equipment health.
- **Which zones are touched:** enterprise, DMZ, supervisory, control, field, safety. Map it against the Purdue model.
- **What did the attacker reach and change?** Controllers, HMIs, engineering workstations, historians, safety systems.
- **How did the attacker get in?** IT compromise, vendor remote access, exposed device, removable media, insider.
- **Can you trust displays?** An attacker can spoof what operators see. Cross-check with independent instruments or field checks.
- **Are backups and golden images clean?** Offline copies of PLC projects and HMI images.
- Use MITRE's [ATT&CK for ICS](https://attack.mitre.org/matrices/ics/) to name techniques and find detection gaps.

## Contain

- **Containment is an engineering decision.** IT containment, such as cutting network links, powering off servers, or blocking protocols, can stop production, trip safety systems, or break control loops that rely on network communication. Check with operations before every cut.
- Prefer **island mode:** disconnect the control network from enterprise and internet at the DMZ, while the plant runs on local control. This is a planned state. Test it ahead of time, not during the incident.
- Disable remote access from vendors and third parties first. It is often the easiest, safest cut.
- Block known malicious IPs, domains, and protocols at the DMZ firewall.
- Preserve before wiping or rebooting: take memory and disk images from Windows assets when operations allows it, record controller state.
- **Do not tip off the attacker unnecessarily.** If they are active in OT and the process is safe, consider monitoring to understand the access path before cutting it, but only if operations and safety agree it is acceptable. Safety always overrides this.
- Move to manual operation, or shut down safely, if the process cannot be trusted.

## Eradicate

- Rebuild compromised Windows assets from known-good images; do not clean in place when you cannot verify.
- Restore PLC logic and configuration from verified offline backups, and compare checksums against the last known-good project. Use vendor procedures.
- Rotate credentials for engineering workstations, HMIs, remote access, and shared accounts. OT accounts often have default or shared passwords.
- Patch or mitigate the vulnerability used, using vendor guidance and outage windows. If patching is not possible, apply compensating controls such as segmentation and allow-listing.
- Remove unauthorized remote access paths, modems, and wireless devices.

## Recover

- Bring systems back in the order operations specifies, with engineering verification at each step: comms, then HMIs, then controllers, then process.
- **Validation:** controller logic matches known-good; process values and alarms behave as expected under test; safety systems tested per procedure; remote access limited and logged; no attacker presence in boundary and jump host logs.
- **Monitoring:** keep heightened passive monitoring of control network traffic, new devices, program downloads, and remote sessions for several weeks.
- Run a joint IT/OT debrief and update the plan. Ask what the operators saw first. They are your best early warning.
- Invest in the CISA-recommended basics: inventory, segmentation, secure remote access, and removing OT from direct internet exposure ([Primary Mitigations to Reduce Cyber Threats to OT](https://cisa.gov/resources-tools/resources/primary-mitigations-reduce-cyber-threats-operational-technology)).

## Notify

Confirm with counsel and your compliance team. OT is where sector rules multiply.

- **Safety and environmental regulators:** if there was a safety event, release, or injury, those regulators have their own rules that are separate from cyber rules.
- **CISA:** voluntary reporting at [cisa.gov/report](https://www.cisa.gov/report) or 1-844-729-2472. **CIRCIA** mandatory reporting is **not in effect**: CISA says reporting is not required until the final rule takes effect, and as of December 2026 the rule is still being finalized.
- **Sector rules (verify the current version):** the TSA Security Directive Pipeline-2021-01 series required pipeline owner/operators to report cybersecurity incidents to CISA no later than 24 hours after identification, per the SD Pipeline-2021-01C text; confirm which revision applies now. Electric sector registered entities have NERC CIP-008 incident reporting duties; confirm timelines with your compliance team. Other sectors (water, chemical, health care, maritime) have their own regimes.
- **NIS2:** essential and important entities: early warning within 24 hours of awareness of a significant incident, notification within 72 hours, final report within one month ([Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html)). Implementation is by member state law.
- **SEC 8-K Item 1.05:** if material, within 4 business days of determination. A plant shutdown often is material.
- **GDPR, HIPAA, state breach laws:** only if personal data was involved. See the [data breach playbook](data-breach-exfiltration.md).
- Customers, insurers, and the OT vendor, per contract.

## Common mistakes

- Running an active vulnerability scan on a live control network.
- Isolating or rebooting a controller or server because "that is what we do for ransomware."
- Pulling IT into OT without an engineer who understands the process.
- Trusting the HMI display as the truth.
- Restoring PLC logic from the last backup without checking the backup is clean.
- Skipping the operators in the investigation.
- Leaving vendor remote access open "because they need it."
- Treating OT as IT with funny protocols.

## References

- [CISA, NSA, et al.: Primary Mitigations to Reduce Cyber Threats to Operational Technology](https://cisa.gov/resources-tools/resources/primary-mitigations-reduce-cyber-threats-operational-technology)
- [NIST SP 800-82 Rev. 3: Guide to Operational Technology (OT) Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/)
- [CISA ICS advisories](https://www.cisa.gov/news-events/ics-advisories)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com), chapter "Incident Response for Operational Technology" (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
