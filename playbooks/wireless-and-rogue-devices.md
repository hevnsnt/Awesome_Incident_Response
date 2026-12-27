# Wireless and Rogue Devices
> Use this when you find an unauthorized access point, evil twin, implanted network device, or unknown device on the wired or wireless network.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new.

A physical device means someone walked in, or an insider plugged it in. Involve security, facilities, and HR early, and treat the device as evidence. See also [physical security](physical-security.md).

## Signs you have this
- WIDS or controller alerts for a rogue or unmanaged access point, or an SSID that mimics yours (evil twin).
- Users report certificate warnings, captive portals or credential prompts on your normal SSID.
- A switch port shows an unknown MAC address, an odd vendor OUI, or multiple MACs behind one port.
- Unknown device on DHCP leases, or a static IP outside your inventory.
- Deauthentication floods against your clients.
- Small hardware found plugged into a port, USB, keyboard cable or power outlet (ATT&CK [T1200 Hardware Additions](https://attack.mitre.org/techniques/T1200/)).
- Adversary-in-the-middle activity, such as ARP spoofing alerts ([T1557](https://attack.mitre.org/techniques/T1557/)).

## First 60 minutes
1. Do not touch or unplug a found device yet. Photograph it in place, with its port, cable and surroundings. Note time and who found it.
2. Pull switch and controller data first: which port, VLAN, MAC, IP, and since when. On Cisco IOS: `show mac address-table`, `show ip dhcp snooping binding`, `show cdp neighbors`. Other vendors use different syntax.
3. For a wireless rogue, locate it with signal strength from your controller or a handheld survey tool. Note BSSID, channel, and security settings.
4. Find which clients connected to it. Their credentials may be exposed.
5. Check what the device could reach: VLAN, subnets, NAC (network access control) state.
6. Check cameras, badge and visitor logs for who was near that location and when.
7. Bring in legal, HR and physical security before confronting anyone.
8. Decide when to remove it. If the attacker is remote, removal alerts them, so capture traffic first.
9. After preserving, disable the port or shut down the AP, then collect the hardware with gloves and a bag, chain-of-custody form attached.
10. Look at logs for traffic that came through the device: authentication, DNS, internal scanning.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Switch CAM and ARP tables | MAC to port to IP mapping | Switch CLI output, saved to file | Aging timers remove entries in minutes |
| DHCP server / snooping logs | Lease time, hostname, MAC | DHCP server logs or switch snooping table | Short lease windows |
| NAC / 802.1X logs | Authentication attempts, device identity | NAC console | Varies |
| Wireless controller / WIDS | BSSID, SSID, channel, detected clients, location | Controller report export | Often 30 days or less |
| Physical device | Fingerprints, model, serial, firmware, storage | Photograph, bag, tag, document chain of custody | Do not power on or connect to a computer without a plan |
| Network captures | What the device did | Capture the port with a SPAN (mirror) session, for example `tcpdump -i <iface> -w rogue.pcap` | Only from start |
| Badge, camera, visitor logs | Who placed it and when | Facilities or security export | Video is often overwritten within weeks |

## Scope
- How long has the device been present? Check first-seen timestamps in DHCP and CAM history.
- What did it connect to, and which VLANs were reachable?
- Which users or devices connected through it? Treat their credentials as exposed.
- Is the device passive (tap, sniffer), active (implant, bridge, C2 back-channel), or a harmless employee gadget?
- Are there more? Sweep the same floor and similar locations; run a wireless survey and compare MAC lists against inventory.
- Was it used as a pivot into servers or cloud?
- Pivot example: all authentications and DNS queries from the rogue device's MAC or IP.

## Contain
- Disable the switch port or AP after capturing traffic. Or move it to a quarantine VLAN if you want to keep watching.
- Force reauthentication and credential reset for users who joined a rogue network.
- Enforce 802.1X or port security and NAC on exposed ports.
> **Warning:** Ripping the device out at once alerts the actor and loses the chance to watch its remote connection. Powering it down may erase volatile data, and unplugging cables loses CAM state. Capture and record first.

> **Warning:** Do not attack back or jam a rogue AP. Intentional interference is illegal in many jurisdictions. Ask counsel.

## Eradicate
- Remove the physical device and replace compromised cabling or hardware if tampering is suspected.
- Rotate Wi-Fi credentials (PSKs), RADIUS secrets and certificates that were exposed.
- Reset passwords and revoke tokens for users who connected through the rogue network.
- Fix the gap: disable unused ports, deploy 802.1X, DHCP snooping, and dynamic ARP inspection, and use WIDS rogue containment only as counsel approves.
- Sweep for additional devices and for compromise of any host the device touched.

## Recover
- Restore network service and re-enable ports only with NAC controls.
- Validation: a fresh survey finds no unknown APs; inventory matches reality; unknown MACs are alerted on; physical access gaps closed.
- Monitor: new MACs per port, new SSIDs resembling yours, deauth bursts, and badge anomalies, for at least 60 days. Re-survey periodically.

## Notify
Confirm with counsel.
- HR and law enforcement if an insider or physical intrusion is involved. Keep the chain of custody.
- If credentials or data were intercepted, regulatory clocks may apply. See the [data breach playbook](data-breach-exfiltration.md) for deadlines.
- Report significant physical or wireless attacks to [ic3.gov](https://www.ic3.gov/) and local police if a crime occurred.

## Common mistakes
- Pulling the device before capturing port, MAC and traffic data.
- Assuming a rogue AP is just an employee's router. Check anyway.
- Jamming or deauthing the rogue AP, which can be unlawful and hits neighbors.
- Forgetting to reset credentials of users who connected.
- Fixing one port and not auditing the others.
- Skipping physical security review.

## References
- MITRE ATT&CK, [T1200 Hardware Additions](https://attack.mitre.org/techniques/T1200/), [T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
