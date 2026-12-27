# Phishing

> Use this when a malicious email, text, or chat message reached users and you need to find who got it, who engaged, and what happened next.

The phases loop. Triage, scope the recipients, contain, then follow whatever the clickers did. If a credential was entered or a session stolen, switch to the [account takeover playbook](account-takeover.md). Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- A user reports a message. Reports are your best detector. Thank them.
- Gateway or Defender alert for malicious URL, attachment, or impersonation.
- Spike in clicks to a newly registered domain.
- Credential harvest page: login prompt on an unfamiliar host, or a legitimate-looking OAuth consent screen.
- Attachment types that need a user to enable content, open a container (ISO, ZIP, OneNote) or run a shortcut.
- "Callback phishing": no link, just a phone number.
- Messages from an internal account that did not send them (a compromised mailbox spreading it).

## First 60 minutes

1. Get the original message as `.eml` or `.msg` with full headers. Do not take a screenshot only.
2. Triage the type, since it decides the next playbook: credential phish ([account takeover](account-takeover.md)), malware ([malware](malware.md)), BEC lure ([BEC](business-email-compromise.md)), callback ([RMM abuse](rmm-abuse.md) if they get a remote tool installed), or consent phish ([SaaS and OAuth abuse](saas-oauth-abuse.md)).
3. Detonate links and attachments in a sandbox, never on a corporate machine. Note redirects, final domain, and any kit fingerprints.
4. Find every recipient: by `NetworkMessageId`, sender, subject, URL or attachment hash.
5. Find every interaction: clicked, opened, entered credentials, downloaded, replied.
6. Soft-delete or quarantine unread copies. Hard-delete only after you export a copy.
7. Block the sender, domain, URL and file hash at gateway, proxy, DNS and EDR.
8. For users who clicked or submitted credentials, treat accounts as compromised: revoke sessions and reset credentials.
9. For users who opened an attachment, isolate the endpoint and open an EDR investigation.
10. Send the reporter a short thank you, and send a short heads-up to recipients. Keep it factual.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Original message with headers | True sender, SPF/DKIM/DMARC results, relay path | Export from mailbox or Defender/Purview Explorer | Users delete. Collect quickly. |
| Email gateway logs and message trace | Recipients, delivery action | Gateway console, Exchange/Defender message trace | Detail window is short. Export now. |
| Defender `EmailEvents`, `EmailUrlInfo`, `EmailAttachmentInfo`, `UrlClickEvents` | Delivery, URLs, attachments, clicks | Advanced hunting | Typically 30 days. Check your tenant. |
| Proxy, DNS, firewall logs | Hosts that connected to the phishing domain, even through personal devices | SIEM or proxy | Depends on your log policy. |
| Entra / IdP sign-in logs | Logins after credential submission | Portal, Graph, Log Analytics | 7 days Free, 30 days P1/P2. |
| EDR telemetry | Process, file and network activity after attachment open | EDR console | Vendor specific. |
| Phishing infrastructure | Kit, domain age, hosting, certificate | Sandbox, URL scan, WHOIS/RDAP | Takedown removes it. Capture first. |

## Scope

Questions:
- How many recipients, and who? Executives and finance are targets.
- Who interacted, and how?
- Did the attacker log in with submitted credentials? When?
- Did the lure come from a compromised internal or partner account?
- Are other messages from the same campaign still arriving under a new subject or domain?

```kusto
// Defender XDR: all recipients of a campaign by sender domain
EmailEvents
| where Timestamp > ago(7d) and SenderFromDomain == "evil.example"
| project Timestamp, NetworkMessageId, SenderFromAddress, RecipientEmailAddress, Subject, DeliveryAction, DeliveryLocation

// Who clicked a URL from that campaign
UrlClickEvents
| where Timestamp > ago(7d) and Url has "evil.example"
| project Timestamp, AccountUpn, Url, ActionType, IsClickedThrough

// Sign-ins from the phishing infrastructure after the click
SigninLogs
| where TimeGenerated > ago(7d) and UserPrincipalName in ("alice@contoso.com","bob@contoso.com")
| project TimeGenerated, UserPrincipalName, IPAddress, AppDisplayName, ResultType, ConditionalAccessStatus
```

Pivot on sender IP, return-path, URL path patterns, and attachment hash. Check whether the same kit hit other tenants (threat intel sharing groups).

## Contain

- Remove the message from all mailboxes. In Defender, use soft delete or move to junk or quarantine as an action, which keeps a recoverable copy.
- Block indicators at every layer you own: mail, web, DNS, endpoint.
- Revoke sessions and reset credentials for submitters (`Revoke-MgUserSignInSession -UserId user@contoso.com`).
- Isolate endpoints that ran an attachment through EDR network containment.
- If the phish was an OAuth consent request, follow the [SaaS and OAuth abuse playbook](saas-oauth-abuse.md).

> **Warning:** Purging the message from mailboxes removes evidence if you have not exported it. Export a sample and the headers first.

> **Warning:** Do not visit the phishing URL from a corporate laptop or your own IP. It tells the actor you are looking, and may fingerprint you. Use an isolated sandbox.

## Eradicate

- Remove persistence the clicker's account or device acquired: rules, MFA methods, OAuth grants, scheduled tasks, startup items, remote tools.
- Reimage endpoints that executed attacker code. Cleaning after malware is a gamble.
- Request takedown of the phishing domain from the registrar and hosting provider. Report to the brand being impersonated.
- Rerun Scope for new messages in the campaign.

## Recover

- Return isolated endpoints only after reimage or a clean EDR assessment.
- Validate: zero remaining copies of the message in any mailbox, no sign-ins from attacker infrastructure, no new connections to the phishing domain for 7 days.
- Monitor: new messages from lookalike domains, URL click alerts, MFA registration changes for impacted users.
- Reinforce, do not punish. Run a short briefing with the real lure as an example.
- Longer term: phishing-resistant MFA, safe links and attachment detonation, a one-click report button, and DMARC enforcement.

## Notify

- Internal: security, IT help desk, affected users, leadership if executives or finance were targeted.
- External: your email provider or anti-phishing vendor (submit samples), the impersonated brand, and registrar or host for takedown.
- If data was accessed through stolen credentials, breach obligations may apply. Confirm with counsel.
- Government reporting channels vary by country. In the US, CISA and the FBI's [IC3](https://www.ic3.gov) take reports. Elsewhere, check your national CERT.

## Common mistakes

- Deleting the message, losing the only copy of the headers.
- Counting clickers but not submitters, or the reverse.
- Resetting passwords without revoking sessions.
- Missing that the lure was sent from a compromised internal account, so the incident is larger than one email.
- Treating a user who reported late as a failure. They are the reason you found it.

## References

- Microsoft, [Phishing investigation playbook](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-phishing)
- Microsoft, [EmailEvents table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table) and [UrlClickEvents table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-urlclickevents-table)
- MITRE ATT&CK, [T1566 Phishing](https://attack.mitre.org/techniques/T1566/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
