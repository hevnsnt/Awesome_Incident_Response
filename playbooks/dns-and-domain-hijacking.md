# DNS and Domain Hijacking
> Use this when your domain's records, nameservers, registrar account or DNS provider were changed without authorization, or traffic is being redirected.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new.

Time matters here. Cached DNS answers live until their TTL (time to live) expires, and the attacker can harvest credentials, mail, and certificates while the change is live.

## Signs you have this
- Users land on a clone of your site, get certificate warnings, or reach the wrong server.
- Email bounces or is missing, or MX records changed.
- Nameserver (NS) records at the registry differ from what you configured.
- Registrar or DNS provider notifications about contact, lock, transfer or record changes you did not make.
- New TLS certificates issued for your names that you did not request (check Certificate Transparency).
- Dangling records pointing to deprovisioned cloud resources (subdomain takeover). ATT&CK lists related behavior at [T1584.002 DNS Server](https://attack.mitre.org/techniques/T1584/002/).
- Federal agencies saw this pattern in the campaign that led to CISA [ED 19-01](https://www.cisa.gov/news-events/directives/ed-19-01-mitigate-dns-infrastructure-tampering).

## First 60 minutes
1. Name a lead and bring in the owners of the registrar and DNS accounts. Communicate out of band; mail may be redirected.
2. Check the current state from outside, from several resolvers: `dig +short NS example.com`, `dig +short MX example.com`, `dig +short A www.example.com @8.8.8.8`, and `whois example.com`. Save the output.
3. Ask the parent registry's servers what delegation they hold: `dig NS example.com @a.gtld-servers.net +norecurse` (for .com; use your TLD's servers). The delegated nameservers appear in the AUTHORITY section.
4. Log in to the registrar and DNS provider (type the URL, never follow email links). Review audit logs, contacts, lock status, users, and API keys.
5. Reset registrar and DNS provider passwords, revoke API keys and sessions, and enable or re-check MFA. Contact the registrar's security team and request a registrar lock or registry lock.
6. Restore the correct NS and records, after saving the malicious values.
7. Lower TTLs only once you control the zone again; high TTLs keep bad answers cached.
8. Search Certificate Transparency (CT) logs for unauthorized certificates (for example `https://crt.sh/?q=%25.example.com`). Ask the issuing CA to revoke bad ones.
9. Assume mail and credentials sent to the attacker's servers were captured. Plan resets for exposed users.
10. Brief customers and partners if users may have been phished.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Registrar account audit log | Who changed what, from which IP | Registrar console or support request | Retention varies by registrar |
| DNS provider audit and change history | Record changes, API key use | Provider console or API export | Varies |
| Passive DNS / DNS query logs | Historic resolution and the redirect target | Your resolver logs; passive DNS services | Resolver logs often short |
| WHOIS / RDAP history | Registrant and nameserver changes | Current `whois`; historical sources from third parties | Not authoritative |
| Certificate Transparency logs | Rogue certificates | crt.sh or CT search tools | Public, durable |
| Mail logs and MX history | Misdirected email | MTA logs, mail provider logs | Short |
| Web and TLS logs on the attacker's destination | What was harvested | Only if you can get them; usually law enforcement | Out of your hands |
| Admin and SSO logs | Account takeover path | IdP and email provider logs | Varies |

## Scope
- How did they get control? Compromised registrar account, phished admin, weak or missing MFA, stolen API key, social engineering of the registrar, compromised DNS provider, or dangling record.
- Which domains and subdomains are affected? Review every domain in the portfolio, including parked ones.
- How long were the bad records live and what were the TTLs?
- What was captured: web logins, mail, API calls, certificates issued?
- Did the attacker use the control to get certificates or reset passwords through email (account recovery)?
- Pivot examples: all CT entries for your names in the past 90 days; all resolver queries that returned the attacker IP; mail log entries during the window.

## Contain
- Regain control of the registrar and DNS accounts first. Everything else is secondary.
- Lock the domain at the registrar. Ask about registry lock for critical domains.
- Revoke rogue certificates and, if you used DNSSEC, check the DS records at the parent and key state.
> **Warning:** Overwriting records without saving the attacker's values loses the redirect target and the timeline. Dump zone data first.

> **Warning:** If the attacker's access is still live (for example a stolen API key), restoring records before revoking access gets them changed again.

- Short TTLs speed the fix, but cached bad answers linger until their TTL expires.

## Eradicate
- Remove attacker access: users, API tokens, OAuth apps, forwarding rules, recovery emails, phone numbers on the registrar, DNS, email and SSO accounts.
- Delete dangling records and rebuild any cloud resources they pointed to.
- Replace all credentials and certificates that may have been exposed. Re-issue TLS certificates and revoke the old ones.
- Confirm that no other domain you own shares the compromised account.

## Recover
- Validation: `dig` against several resolvers returns correct NS, MX, A, and TXT; the registry shows correct delegation; CT logs show no new unauthorized certificates; mail flows normally.
- Harden: registrar lock and registry lock for key domains, hardware-key MFA on registrar and DNS accounts, restricted API keys, minimal users, alerts on record changes, and DNSSEC where you can operate it safely.
- Monitor: CT log monitoring for your names, DNS record change alerts, and periodic inventory of subdomains and dangling records, for at least 90 days.

## Notify
Confirm with counsel.
- Registrar, DNS provider and CA security teams.
- Customers and partners if they could have been phished or their data captured. Regulatory clocks (GDPR 72 hours, HIPAA 60 days, SEC 8-K 4 business days after materiality) may start if personal data or material impact is involved. See the [data breach playbook](data-breach-exfiltration.md) for sources. If the attacker came in through a mail or SSO account, also see [account takeover](account-takeover.md).
- Report to [ic3.gov](https://www.ic3.gov/). Federal agencies follow [ED 19-01](https://www.cisa.gov/news-events/directives/ed-19-01-mitigate-dns-infrastructure-tampering).

## Common mistakes
- Fixing the record without securing the registrar account that was used to change it.
- Coordinating by email when email is redirected.
- Forgetting certificates issued while the attacker had control.
- Not saving the attacker's records first.
- Ignoring forgotten domains and subdomains.
- Leaving old, weak or shared accounts on the registrar.

## References
- CISA, [ED 19-01 Mitigate DNS Infrastructure Tampering](https://www.cisa.gov/news-events/directives/ed-19-01-mitigate-dns-infrastructure-tampering)
- MITRE ATT&CK, [T1584.002 DNS Server](https://attack.mitre.org/techniques/T1584/002/)
- IETF, [RFC 8499 DNS Terminology](https://www.rfc-editor.org/rfc/rfc8499)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
