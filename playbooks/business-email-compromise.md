# Business Email Compromise (including wire fraud)

> Use this when someone is using a real or spoofed business mailbox to redirect payments, change bank details, or trick staff into sending money or data. If money has moved, the clock is the bank's, not yours.

The phases loop. If money already left, run the financial track (below) and the technical track in parallel. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- A vendor "changed bank accounts" or "needs the invoice paid to a new account".
- An executive "needs gift cards", or "is in a meeting, handle a wire quietly".
- Replies in a real thread from a lookalike domain, or from the real mailbox but with a Reply-To or rule that hides responses.
- Inbox rules that move messages with words like "invoice", "payment", "wire", "bank" to RSS Feeds, Archive or Deleted Items, or that mark them read.
- Mailbox forwarding to an external address, or a new delegate.
- Sign-ins to the finance or executive mailbox from unfamiliar locations (see the [account takeover playbook](account-takeover.md)).
- Vendor tells you they never sent the invoice, or your vendor was the one compromised.

How it started decides the response. Two flavors:
1. **Your mailbox was taken over.** You have a technical incident.
2. **Spoofed or lookalike domain, no compromise.** You have a fraud and email-security incident. Check before you assume. If the request came by voice or video, see [deepfake and social engineering](deepfake-social-engineering.md).

## First 60 minutes

1. **If a payment was sent, call your bank's fraud or treasury desk now.** Ask for a wire recall or a "request for return of funds" and give the transaction details. Do this before anything else on this list.
2. File a complaint at [ic3.gov](https://www.ic3.gov). The FBI's IC3 Recovery Asset Team works with financial institutions and field offices to try to freeze fraudulent transfers. Include transaction ID, amounts, dates, sending and receiving bank, account numbers and the email headers.
3. Call law enforcement per your counsel and insurer's instructions. Tell your cyber insurer early, since many policies require notice and may include a breach coach.
4. Preserve the fraudulent emails in original form (`.eml` with full headers). Do not forward, which rewrites headers.
5. Determine which flavor: pull message trace and header data for the fraud emails. Did they come from your tenant or an external lookalike?
6. If a mailbox was accessed, run the [account takeover playbook](account-takeover.md): export rules and logs, then revoke sessions and review rules.
7. Freeze payment-detail changes. Require out-of-band callback verification, on a number from your own records, for every pending change.
8. Review every payment released in the last 30 days to the same vendor or payee.
9. Contact the real vendor on a known number. They may be compromised too. Tell them what you found.
10. Write down times. Banks and investigators will ask for a clean timeline.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Fraudulent emails (original `.eml`) | Headers, SPF, DKIM, DMARC results, true sender, relay path | Export from mailbox, or Defender/Purview Explorer | Deleted items can be purged. Hold the mailbox early. |
| Message trace | Who sent what to whom and when | Exchange admin center or Defender message trace | Detail depth is limited. Pull it immediately. |
| Mailbox rules and forwarding | Attacker persistence | `Get-InboxRule -Mailbox user@contoso.com`, `Get-Mailbox user \| fl Forwarding*`, `Get-TransportRule` | Live config. Export first. |
| Unified audit log | Rule creation, mail access, sends | `Search-UnifiedAuditLog` filtered to the mailbox | Default 180 days. |
| Entra sign-in logs | Attacker source IPs | Portal, Graph | 7 days Free, 30 days P1/P2. |
| ERP/AP records | Who changed vendor bank details, who approved | AP system audit trail | Application specific. |
| Bank records | Wire confirmation, beneficiary info | Bank | Ask for copies today. |
| Domain registrations | Lookalike domain age and registrar | WHOIS/RDAP | Takedowns erase it. Screenshot first. |

**On Microsoft 365?** [Compass Respond](https://compass.trifident.com/respond) (early access) collects the mailbox rules, forwarding, delegation, sign-in and audit evidence into one timeline, and proposes containment for a person to approve. See [cost, access and limits](account-takeover.md#microsoft-365-shortcut-compass-respond). *Disclosure: this guide's author develops and maintains Compass, and uses Respond on Microsoft 365 incidents.*

## Scope

- When did the first suspicious mail arrive and who received it?
- Which mailboxes did the attacker access? Check for sign-ins and `MailItemsAccessed` audit events where available.
- Which vendors and customers got fraudulent mail from you?
- Which payments went out after the first fraud date? Include any "change of bank details" approved in that window.
- Did the attacker read finance threads for weeks to time the scam? Assume yes and widen the window.

```powershell
# Exchange Online: forwarding and rule review across mailboxes
Get-Mailbox -ResultSize Unlimited |
  Where-Object { $_.ForwardingSmtpAddress -or $_.ForwardingAddress } |
  Select-Object UserPrincipalName, ForwardingSmtpAddress, ForwardingAddress, DeliverToMailboxAndForward

# Tenant-wide mail flow rules that redirect or BCC
Get-TransportRule | Select-Object Name, State, RedirectMessageTo, BlindCopyTo
```

```kusto
// Defender XDR: mail from lookalike domain to finance
EmailEvents
| where Timestamp > ago(30d)
| where SenderFromDomain in ("contoso-corp.com","c0ntoso.com")
| project Timestamp, SenderFromAddress, RecipientEmailAddress, Subject, DeliveryAction, NetworkMessageId
```

## Contain

- Recall wires and ACH through the bank. Early recall has the best odds, but nothing is guaranteed.
- Revoke sessions, reset credentials and remove the attacker's rules on compromised mailboxes.
- Block the lookalike domain at the mail gateway and web proxy.
- Pause automated payment approvals for impacted vendors until verified.
- Add a banner or hold for external senders with display names matching executives.

> **Warning:** Removing forwarding rules and resetting the password alerts the attacker. Export the rules, headers and sign-in logs first. If money is in flight, speed beats stealth.

> **Warning:** Do not reply to the fraudster from the real thread to "play along" without law enforcement guidance. It can contaminate the evidence and tip them off.

## Eradicate

- Remove malicious rules, forwards, delegates, OAuth consents ([SaaS and OAuth abuse](saas-oauth-abuse.md)) and attacker-added MFA methods.
- Reset credentials and re-enroll MFA on every touched account.
- Find how the attacker got in. If it was a phishing email, follow the [phishing playbook](phishing.md). Hunt for the same sender, IP and rule patterns on other mailboxes.
- Check the vendor side. If a partner is compromised, share indicators with them.

## Recover

- Restore normal payment flow with the new control: callback verification to a known number, two approvers above a set threshold, vendor bank changes held for a waiting period.
- Validate: no new rules or forwards for 14 days, no attacker IP sign-ins, and a clean sample of the last 30 days of vendor changes confirmed by phone.
- Monitor: alerts on mailbox rule creation with finance keywords, external forwarding, new lookalike domains for your brand, and failed DMARC for your domain.
- Publish DMARC at `p=reject` once you have fixed legitimate senders.

## Notify

- Bank (first), then cyber insurer, FBI IC3, legal counsel.
- Affected vendors and customers, who may be a target of the same actor.
- If personal data was in the mailbox (HR, payroll, health), breach notification laws may apply. See the [data breach playbook](data-breach-exfiltration.md) and confirm deadlines with counsel.

## Common mistakes

- Waiting for the forensics to finish before calling the bank.
- Verifying a bank-detail change by replying to the email that asked for it.
- Cleaning one mailbox and missing the second one the attacker used.
- Assuming "no compromise" because no malware was found. BEC is mostly credentials and mail rules.
- Not telling the vendor, who is likely being used against someone else too.

## References

- FBI IC3, [Report a crime](https://www.ic3.gov) and the [IC3 annual report](https://www.ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf) section on the Recovery Asset Team
- Microsoft, [Get-InboxRule](https://learn.microsoft.com/en-us/powershell/module/exchange/get-inboxrule), [Search-UnifiedAuditLog](https://learn.microsoft.com/en-us/powershell/module/exchange/search-unifiedauditlog), [Get-TransportRule](https://learn.microsoft.com/en-us/powershell/module/exchange/get-transportrule)
- Microsoft, [Audit solutions overview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview)
- MITRE ATT&CK, [T1114.003 Email Forwarding Rule](https://attack.mitre.org/techniques/T1114/003/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
