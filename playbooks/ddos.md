# DDoS
> Use this when services are slow or unreachable because of overwhelming traffic or request volume, or when you receive a DDoS extortion threat.

Phases loop. Scope, contain, eradicate, then repeat whenever new evidence expands the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain, and do not declare eradication until a scoping pass finds nothing new.

A DDoS is often noisy cover. Keep one analyst looking for intrusion while everyone else fights the flood.

## Signs you have this
- Sudden spike in bandwidth, packets per second, connections or requests per second.
- Firewall, load balancer or origin servers at connection-table or CPU limits.
- Many requests from varied IPs hitting one URL, such as login, search or an expensive API endpoint.
- Large volumes of UDP from reflection sources (DNS, NTP, memcached and similar), or SYN floods with no completed handshakes.
- An extortion email or message threatening an attack unless you pay.
- Legitimate users report timeouts while internal monitoring shows the app itself is healthy.
CISA, FBI and MS-ISAC group techniques into volumetric, protocol and application-layer attacks. Match your response to the layer ([CISA guidance](https://www.cisa.gov/resources-tools/resources/understanding-and-responding-distributed-denial-service-attacks)).

## First 60 minutes
1. Confirm it is an attack and not a flash crowd, bad deploy, expired certificate or upstream outage.
2. Identify the layer: saturated link (volumetric), exhausted state tables (protocol), or expensive requests (application).
3. Call your ISP or upstream provider and your DDoS mitigation or CDN vendor. Link saturation cannot be fixed on your side of the pipe.
4. Enable or tighten mitigation: scrubbing service, CDN proxying, rate limits, geo or ASN controls where acceptable.
5. Open an incident channel with a named lead and a log of changes. Record start time.
6. Capture a sample of the traffic while it is happening (see evidence).
7. Check for a parallel intrusion: unusual logins, firewall config changes, data transfers.
8. Communicate status to stakeholders on a schedule. Customers are waiting.
9. Do not pay an extortion demand without legal advice. Payment does not guarantee the stop.
10. Preserve the extortion message with headers.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| NetFlow / IPFIX / cloud flow logs | Top talkers, protocols, ports | Flow collector or cloud flow logs | Sampling may hide detail |
| Packet capture sample | Attack type, payload, flags | `tcpdump -nn -i eth0 -c 10000 -w ddos.pcap` on a span or edge host | Only while attack is ongoing |
| Web server / CDN / WAF logs | URL, user agent, IP, status codes | Log exports; CDN dashboard | CDN retention is short on some plans |
| Server connection state | SYN backlog, established counts | `ss -s`, `ss -tan state syn-recv` | Live state only |
| Provider tickets and emails | Timeline and upstream view | Save all correspondence | None |
| Extortion note | Actor claims, wallet, deadline | Save full message headers | None |

## Scope
- Which services, IPs and DNS names are targeted? Is it one or many?
- Which layer and which protocols? Top source ASNs, top URLs, top user agents.
- Is the attack constant, pulsing or shifting vectors? Shifting suggests a human adjusting.
- Is the origin IP exposed? If attackers hit the origin directly, a CDN will not help until you restrict origin access.
- Could this be hiding intrusion, fraud or data theft? Check authentication logs and config changes.
- Pivot example: group web logs by URL and count; find the one path generating most load.

## Contain
- Move traffic through scrubbing or a CDN; restrict origin to accept only that provider's IP ranges.
- Rate limit or challenge the abused endpoints. Cache what you can. Serve a static page for the targeted site.
- Block specific sources or protocols when clearly malicious (for example, UDP from reflection ports you do not use).
- **Warning: tips off the attacker.** Visible mitigation changes cause attackers to change vector. Keep notes so you can undo overly broad rules.
- **Warning: destroys evidence.** Rebooting servers or rotating logs under pressure wipes connection state and the capture window.
- **Warning: collateral damage.** Geo-blocking and aggressive rate limits block real customers. Review rules as soon as the attack drops.

## Eradicate
There is nothing to remove from your network in a pure DDoS, but verify that:
- No botnet agents run on your own systems (compromised IoT, servers abused as reflectors). Open resolvers and exposed amplification services should be closed.
- No intrusion happened under cover.
- Temporary emergency rules are documented, and either made permanent or removed.

## Recover
- Return to normal routing step by step. Watch for a second wave.
- Validation: latency and error rates back to baseline for 24 hours, origin only reachable through your protection layer, emergency rules reviewed.
- Monitor: traffic baselines and alerts on pps and rps, not just bandwidth. Test your runbook with the provider on a schedule.

## Notify
Confirm with counsel.
- Upstream provider, DDoS vendor, customers, and executives.
- Report to the FBI ([ic3.gov](https://www.ic3.gov/)) and your sector ISAC, especially with an extortion demand.
- Check contract SLAs for credits or notice obligations. If you suspect data was affected, use the [ransomware playbook](ransomware.md) notification list.

## Common mistakes
- Calling the provider too late.
- Leaving the origin IP public so the CDN is bypassed.
- Mitigation rules that nobody remembers to remove.
- Assuming a DDoS means no breach.
- Not measuring requests per second, only bandwidth.
- Paying the extortion demand.

## References
- CISA, FBI, MS-ISAC, [Understanding and Responding to DDoS Attacks](https://www.cisa.gov/resources-tools/resources/understanding-and-responding-distributed-denial-service-attacks)
- CISA, [2024 update announcement](https://www.cisa.gov/news-events/alerts/2024/03/21/cisa-fbi-and-ms-isac-release-update-joint-guidance-distributed-denial-service-techniques)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
