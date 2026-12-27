# Deepfake and AI-Enabled Social Engineering

> Use this playbook when someone used cloned voice, fake video, or an AI-generated persona to impersonate an executive, employee, vendor, or customer, to get money, access, or information. Also use it when a deepfake of your people or brand is circulating.

Do not argue about whether it is a deepfake. You do not need to prove that. You need to stop the money, secure the accounts, and preserve what you have. Detection tools are unreliable evidence. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- A call, voicemail, or video meeting from a "CEO," "CFO," or "IT" asks for an urgent wire, gift cards, a password reset, or an MFA code.
- A request that comes with pressure, secrecy, a new payment account, or a break from normal process.
- Audio that sounds right but oddly flat, with strange pauses; video with glitches around the face or mismatched lip sync. These are weak signals. Many fakes are good.
- Text or voice messages that impersonate senior officials, asking the target to move to another messaging app. The FBI has warned of exactly this pattern ([IC3 PSA250515](https://www.ic3.gov/PSA/2025/PSA250515)).
- Help desk calls where a "user" with a convincing voice asks for a reset or a new MFA device.
- A job candidate with an odd video, or who will not do live checks, in a remote-hire process (see [insider threat](insider-threat.md)).
- A fake video or audio clip of an executive posted online or sent to press and staff.
- Non-consensual intimate or harassing fakes of an employee.

## First 60 minutes

1. **If money moved, call the bank now** and run the financial track of the [BEC playbook](business-email-compromise.md). Ask the sending bank to recall the wire and to start the fraud recall process with the receiving bank. Minutes matter. Then file a report with the FBI at [IC3](https://www.ic3.gov/); IC3's Recovery Asset Team works with banks to try to freeze funds through the Financial Fraud Kill Chain ([IC3 annual report](https://ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf)).
2. **Preserve the media.** Save voicemails, call recordings, meeting recordings, chat logs, emails, and metadata. Do not forward or re-encode; export the originals and hash them.
3. **Capture phone and meeting details:** caller ID, number, time, platform, meeting ID, participants, IPs from the meeting platform admin logs.
4. **Verify through a known channel.** Call the real person back on a number you already had, not one supplied in the message.
5. **Identify what was disclosed or changed:** credentials, MFA codes, payment details, reset approvals, new MFA devices, forwarding rules.
6. **Secure accounts at risk.** Follow the [account takeover playbook](account-takeover.md): export first, then reset passwords, revoke sessions and remove unknown MFA methods. Review recent help desk tickets.
7. **Find other targets.** Check who else got similar calls or messages: finance, help desk, assistants, HR.
8. **Warn the likely next targets** with a short alert that says what the attack sounds like, and the verification step to use.
9. **Check the payment trail:** vendor master data changes, invoice approvals, new beneficiaries.
10. **Brief legal and communications** if a public fake exists or customers were targeted.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Voicemail, call recordings, softphone logs | Audio sample, number, time | Export from the phone system, keep originals | Voicemail may auto-delete. |
| Meeting platform logs (Teams, Zoom, Meet) | Participants, join IPs, recordings, chat | Admin audit logs; recording export | Retention varies by plan. |
| Email and chat | Pretext messages, links, attachments | Message trace, full headers; chat export | Short trace windows. |
| Carrier records | Call origin, spoofing indicators | Request via counsel or law enforcement | Retention varies by carrier. |
| Bank and payment records | Wire details, beneficiary, timing | Bank, ERP, payment system | Time critical for recall. |
| Help desk tickets and identity logs | Reset requests, MFA changes, caller verification steps | ITSM, Entra, Okta audit logs | Standard retention. |
| Public posts | Where the fake circulates | Screenshots with URLs and time; platform report IDs | Posts get deleted. |
| Source audio and video of the impersonated person | What an attacker may have trained on | Public interviews, earnings calls, social posts | Not evidence of attack, but helps scope risk. |

## Scope

- What was the objective: money, credentials, data, remote-hire access, reputation harm?
- Who was targeted, and who answered?
- Did the attacker have inside information (org chart, travel schedule, vendor names, an open invoice)? If yes, hunt for the source: a breach, a compromised mailbox, public posts, or an insider.
- Is this one call or a campaign against several employees or partners?
- Did the attacker get a foothold: an MFA device, a new password, a remote support session?
- Is a fake in public, and where does it spread?

Pivots: search mail and phone logs for the same number, domain, or meeting link; search the IdP for new MFA registrations and resets in the same period; search finance for vendor bank-detail changes.

## Contain

- **Stop and recall payments** through the bank right away. Ask for a recall request, and report to IC3 promptly.
- **Preserve before reset.** Take screenshots and exports of sessions and settings first. Then revoke sessions, remove unauthorized MFA methods, and reset credentials.
- If a help desk was socially engineered, freeze reset and MFA changes for the affected users, and require a documented call-back to a known number until you finish.
- Block the attacker's numbers, domains, and meeting links. Report impersonation accounts to the platforms.
- Put a temporary rule in place: payment changes and urgent transfers need a second approver and a call-back on a known number.
- For a public fake, report it to the platform, use takedown channels, and prepare a short factual statement that confirms what is real.
> **Warning:** Do not tip off an attacker who is still engaged in a live scam against you if law enforcement wants to observe. Ask counsel and the FBI first.

## Eradicate

- Remove attacker footholds: unknown MFA devices, mailbox rules, forwarding, OAuth grants, remote access tools.
- Fix the process hole: weak verification at the help desk, single-approver payments, vendor bank changes by email.
- Reduce public voice and video material of executives where practical, and brief them on risk. Do not rely on this alone.
- Review authentication for sensitive actions. Move to phishing-resistant MFA, and require in-person or strongly verified identity for reset of high-risk accounts.

## Recover

- Restore any funds or accounts you can, and confirm the final status of the bank recall.
- **Validation:** payment and master-data changes reviewed and corrected; MFA and session inventory clean for affected users; call-back and dual-approval controls tested with a drill; no similar requests succeed in a simulated test.
- **Monitoring:** watch for repeat contact on new numbers and for stolen data being used in follow-up attacks; monitor brand and executive impersonation online.
- Train finance, help desk, and executive assistants with real examples of what happened. A short exercise beats a long policy.

## Notify

Confirm with counsel.

- **Bank:** immediately for any transfer. Request a recall and give the details.
- **FBI IC3:** file a report with transaction details; time matters for fund freeze.
- **Law enforcement:** local police for threats or harassment.
- **Platforms:** report fakes and impersonation accounts. Under the federal Take It Down Act, covered platforms must remove reported non-consensual intimate imagery within 48 hours of a valid request; the requirement took effect May 19, 2026 ([FTC](https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act)).
- **Data breach laws:** if the scam got personal data or credentials that expose personal data, the usual clocks apply: GDPR 72 hours after awareness, HIPAA 60 calendar days, California 30 calendar days, and others. See the [data breach playbook](data-breach-exfiltration.md).
- **SEC 8-K Item 1.05:** if the incident is material, within 4 business days of determination. A large fraud loss can be.
- **Insurers:** crime and cyber policies often need prompt notice, and may require a specific verification procedure to have been followed.
- **Employees and affected individuals:** HR and counsel handle harassment and intimate-image cases with care.

## Common mistakes

- Spending time on "is this really AI?" while the wire clears.
- Replying on the same channel to verify.
- Calling back the number the attacker gave you.
- Treating a failed deepfake detector result as proof either way.
- Training people to spot glitches. Train them to follow a verification procedure regardless of how real it looks.
- Resetting the compromised accounts without capturing what the attacker changed.
- Letting finance fix the vendor record without telling security.

## References

- [FBI IC3 PSA250515: Senior US officials impersonated in malicious messaging campaign](https://www.ic3.gov/PSA/2025/PSA250515)
- [FBI IC3 PSA251219: Senior U.S. officials continue to be impersonated in malicious messaging campaign](https://www.ic3.gov/PSA/2025/PSA251219)
- [FBI IC3 2024 Internet Crime Report](https://ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf)
- [FTC: Complying with the Take It Down Act](https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act)
- [MITRE ATT&CK: Phishing: Spearphishing Voice (T1566.004)](https://attack.mitre.org/techniques/T1566/004/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)
- Related: [Business email compromise](business-email-compromise.md), [Account takeover](account-takeover.md), [Phishing](phishing.md), [Data breach and exfiltration](data-breach-exfiltration.md), [Insider threat](insider-threat.md) (fake remote hires)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
