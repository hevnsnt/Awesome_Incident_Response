# Extortion Without Encryption

> Use this playbook when someone demands money, or threatens to leak data or attack you, and nothing has been encrypted. Data theft extortion, DDoS threats, and "we will email your customers" threats all land here.

Your files still open. That makes it feel less urgent than ransomware. It is not. The attacker already has what they need, and the clock on legal notification may already be running.

## Signs you have this

- An email, portal message, phone call, or postal letter demanding payment, with a deadline.
- A claimed leak-site listing or a post naming your company.
- Sample files, screenshots, or credentials attached "as proof."
- Threats aimed at executives, employees, or customers (including customers receiving threatening mail).
- A DDoS "demo" followed by a demand.
- Contact through a channel that is not your normal one, such as a personal phone, social media DM, or the support form.

## First 60 minutes

1. **Do not reply and do not pay.** No engagement of any kind until legal, the incident commander, and (if you have one) your cyber insurer's breach coach are in the room.
2. **Preserve the demand.** Save the original message with full headers, screenshots, attachments, and any URLs. Hash files. Do not click links; open them only from an isolated analysis system. Link-bearing leak portals can fingerprint visitors.
3. **Open a privileged investigation** through counsel.
4. **Test the claim.** Compare the proof samples against your data. Which system do they come from? Which date range? Is the data real, old, public, or recycled from a previous breach? Sample timestamps and field formats usually point to a source system.
5. **Find the access path** the same way you would for [data exfiltration](data-breach-exfiltration.md): identity, host, API, vendor. Assume the attacker may still have access.
6. **Check for a third party.** Did the data come from a vendor, a SaaS tenant, or a contractor laptop?
7. **Set up a single communications channel** for the incident (out-of-band if your email might be compromised).
8. **Brief executives** with a one-page status. Tell them what is known, unknown, and the legal clocks you are tracking.
9. **Notify your insurer** per policy terms. Late notice can affect coverage.
10. **Contact law enforcement** (FBI field office or [IC3](https://www.ic3.gov/)) once counsel agrees. CISA accepts voluntary reports at [cisa.gov/report](https://www.cisa.gov/report).

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Extortion message(s) | Wording, deadlines, contact method, wallet or portal addresses | Export as original message source (.eml or .msg) plus screenshots | Messages from portals may disappear. Capture immediately. |
| Proof-of-data samples | What the attacker really has | Store on an isolated system, hash, compare to your data | Do not open in a production workstation. |
| Mail gateway and phone logs | Other recipients, other threats | Gateway search by sender, subject, URL | Gateways keep short windows. |
| Identity, EDR, proxy, cloud audit logs | Access path | As in the [exfiltration playbook](data-breach-exfiltration.md) | Short retention. Export now. |
| Leak-site and dark web monitoring | Whether data is already posted | Threat-intel vendor or your counsel's engaged firm | Listings can be edited or removed. Screenshot with date. |
| Wallet addresses and payment instructions | Link to known actors, sanctions risk | Give to counsel and law enforcement | n/a |

## Scope

- Is the claim true? Rate it: confirmed, plausible, unverified, disproved.
- What data classes are in the sample? That decides your notification duties.
- Does the attacker have more than they showed?
- Is there a **second threat** (DDoS, defacement, contacting customers, SWATting or harassment of staff)? Plan for it separately.
- Does the same group have access to other victims in your supply chain? Ask your vendors and peers.

Pivots: search your data for the sample's unique values (a rare customer ID, a synthetic canary record) to find which system leaked it. If you plant canary or honey records in databases, this is when they pay off.

## Contain

- **Do not tip off the attacker by locking everything down visibly before you know the path.** If the attacker still has access, a sudden full reset can trigger the leak early. Plan containment, then do it in one move. Take counsel's view on timing.
- Rotate credentials and keys the attacker could have reached, revoke sessions and tokens, and block known infrastructure.
- Prepare for the DDoS follow-up: contact your CDN or DDoS provider, confirm runbooks.
- Warn staff and executives about harassment and impersonation attempts. Tell them not to respond to anyone claiming to be the attacker, a "negotiator," or a "data recovery" service.
- Capture, then remove, any leaked data on sites you control or can reach through takedown (counsel decides).

## Eradicate

- Remove the access path and any persistence (see the exfiltration playbook).
- Hunt for additional tooling that could support a second extortion round: web shells, remote access tools, cloud IAM backdoors.
- Reset secrets, not just passwords: API tokens, signing keys, service accounts, database credentials.

## Recover

- Restore service access in stages and confirm each stage with log review.
- **Validation:** attacker access path closed and confirmed; no attacker infrastructure in logs; all affected secrets rotated; sample data traced to a source system.
- **Monitoring:** keep leak-site monitoring for months. Watch for the data resurfacing, for phishing that uses it, and for credential stuffing. Offer monitoring to affected individuals where counsel recommends.
- Decide in advance who answers customer, press, and employee questions, and use one script.

## Notify

Confirm everything with counsel. Paying or not paying is a business and legal decision that includes sanctions exposure.

- **OFAC:** payments to sanctioned persons or regions can create liability even when you did not know. OFAC's [updated advisory](https://ofac.treasury.gov/media/912981/download) describes sanctions risk and what it treats as mitigating factors, such as a risk-based compliance program, and prompt reporting to law enforcement. Screen before any payment.
- **FinCEN:** [advisory FIN-2021-A004](https://www.fincen.gov/resources/statutes-regulations/guidance/ransomware-advisory-2021) covers reporting for financial institutions that process ransom payments.
- **NYDFS covered entities:** notice of a cybersecurity incident within 72 hours of determination; **notice of any extortion payment within 24 hours** of paying, and a written explanation within 30 days ([23 NYCRR 500.17](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.17)).
- **Data breach laws:** if the claim is true, the same clocks as in the [data breach playbook](data-breach-exfiltration.md) apply: GDPR 72 hours after awareness, HIPAA 60 calendar days, California 30 calendar days, and the rest. Threat of leak is not the same as breach, but a confirmed copy is.
- **SEC 8-K Item 1.05:** within 4 business days after you determine the incident is material. Extortion with data theft can be material even with no downtime.
- **CIRCIA:** not in effect. Reporting is voluntary until CISA's final rule takes effect. As of December 2026 CISA says it is still working on the final rule.
- Insurer, customers under contract, and law enforcement as described above.

## Common mistakes

- Paying to "make it go away" without verifying the claim, the path, or sanctions status. There is no way to verify deletion.
- Letting an executive or sales contact reply from a personal account.
- Opening leak-portal links from a production laptop.
- Assuming "no encryption" means "no outage coming." Many attackers pair extortion with a later DDoS or an encryption stage.
- Failing to notify regulators because "nothing was lost." Copied data is lost data.
- Using the attacker's timeline as your timeline. Their deadline is not a legal deadline.

## References

- [CISA: StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [OFAC: Updated Advisory on Potential Sanctions Risks for Facilitating Ransomware Payments](https://ofac.treasury.gov/media/912981/download)
- [FinCEN: FIN-2021-A004](https://www.fincen.gov/resources/statutes-regulations/guidance/ransomware-advisory-2021)
- [FBI IC3](https://www.ic3.gov/)
- [CISA: CIRCIA](https://www.cisa.gov/topics/cyber-threats-and-advisories/information-sharing/cyber-incident-reporting-critical-infrastructure-act-2022-circia)
- Related: [Data breach and exfiltration](data-breach-exfiltration.md)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
