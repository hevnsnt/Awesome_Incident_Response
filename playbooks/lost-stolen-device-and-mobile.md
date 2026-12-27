# Lost or Stolen Device and Mobile

> Use this playbook when a laptop, phone, tablet, security key, or removable drive that holds company data or access is lost, stolen, seized, or left somewhere you do not control. It also covers a suspected SIM swap.

Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

The central question is simple: **could someone read the data or use the sessions on that device?** If the disk was encrypted and locked, the answer is often no, and the paperwork is lighter. Do not guess. Check.

## Signs you have this

- A user reports a missing device, or a device left at an airport, hotel, taxi, or border.
- The device is offline in MDM and has been for days, or its last check-in location is unexpected.
- A burglary or car break-in report that includes company hardware.
- A phone suddenly loses service: possible SIM swap or number port-out.
- MFA prompts or password reset emails the user did not request.
- A device is seized by border or other authorities.
- A removable drive or hardware token is missing.

## First 60 minutes

1. **Get the facts from the user,** calmly and without blame. What device, when last seen, where, locked or unlocked, who could access it, whether a PIN was on a sticky note, was it in a bag with a token or recovery key.
2. **Identify the device** in MDM or asset inventory: serial, OS, owner, encryption status, last check-in, enrolled apps and accounts.
3. **Check encryption state.** Use the encryption report in your MDM (BitLocker, FileVault, iOS and Android device encryption). You cannot run `manage-bde -status` on a device you do not have, so the MDM record is your evidence. Confirm whether recovery keys are escrowed.
4. **List what the device could access:** email, SSO apps, VPN certificates, cloud CLI credentials, SSH keys, password manager sessions, browser saved logins, local files.
5. **Look at recent sign-in activity for the user** before you cut access: new locations, new devices, odd token use. That tells you whether someone is already using it.
6. **Decide lock, locate, or wipe,** using the Contain section, including the evidence warning.
7. **Revoke the sessions and tokens** that came from the device (details below). If you see sign-ins you do not recognize, switch to the [account takeover playbook](account-takeover.md).
8. **Reset credentials** the user typed on the device, and rotate any secrets stored on it.
9. **If a SIM swap is suspected,** call the carrier from another phone and lock the line (see below).
10. **File reports:** police report for theft, with the serial number; internal incident record with times.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| MDM / endpoint management | Last check-in, location (if enabled), encryption status, installed apps | Intune, Jamf, Workspace ONE, Google endpoint management consoles | Location data is limited and policy dependent. |
| Identity provider logs | Sign-ins and token use after the loss | Entra sign-in logs; Okta System Log | Short on lower tiers. Export. |
| VPN, ZTNA, and certificate logs | Connections from the device | VPN or ZTNA console | Often 30 to 90 days. |
| Cloud and SaaS audit logs | Data accessed from the device's sessions | Purview audit search; app-specific logs | Per license. |
| EDR | Last telemetry, any post-loss activity | EDR console | Offline devices stop reporting. |
| Escrowed recovery keys | Proof that encryption was in place | MDM or directory key store | Keys are not proof the device was encrypted; check status. |
| Police report, carrier records | Theft record, SIM change history | Police, carrier | Carrier retention varies. |

## Scope

- What data was on the device, and where else is it stored? Was it synced, or only local?
- Was the disk encrypted with a strong method and was the device locked when lost?
- Were there plaintext secrets, tokens, or keys? Browser profiles, `~/.ssh`, `~/.aws`, kubeconfigs, password manager vaults.
- Is there any sign of unauthorized access since the loss?
- Was the loss opportunistic, or targeted at this person (travel to a high-risk location, executive, admin)?
- How many people's personal data is on it? Think of exported spreadsheets, downloaded mail archives, customer files.

Pivots: filter sign-ins by device ID and by user for the 24 hours around and after the loss; look for new MFA registrations, new app consents, and password reset events.

## Contain

- **Revoke sessions and tokens first.** In Entra, an administrator can revoke a user's refresh tokens with `Revoke-MgUserSignInSession`; Microsoft's documentation names a lost or stolen device as the typical reason ([docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession?view=graph-powershell-1.0)). In Okta, clear the user's sessions (event `user.session.clear` in the System Log). Access tokens can stay valid for a short time, so also reset the password and block the device in conditional access.
- **Lock before wipe when there is a chance of recovery or a legal need.** Remote wipe is irreversible and destroys evidence, including data that proves whether anything was accessed. Intune's *Wipe* action factory resets and removes all data ([docs](https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/devices-wipe)). On supervised Apple devices, Managed Lost Mode lets you lock and locate, and the Erase Device command wipes ([Apple](https://support.apple.com/guide/security/managed-lost-mode-and-remote-wipe-secc46f3562c/web)).
- **Wipe when:** the device is not encrypted, or contains highly sensitive data, or there is evidence someone is using it, or recovery is unlikely. Record the decision and time.
- **A wipe command only runs when the device connects.** It will not work on a powered-off, offline, or airplane-mode device. Keep the revoke and password reset in place in the meantime.
- For BYOD, use selective wipe or app protection policies. Do not wipe personal data without counsel's approval.
- **SIM swap or port-out:** contact the carrier, lock the line, add a port-out PIN, and move MFA away from SMS to phishing-resistant methods. Check accounts that use SMS recovery.
- Disable or remove hardware security keys and certificates tied to the device. Re-enroll the user on a new key.

## Eradicate

- Remove the lost device's identity, certificates, VPN profiles, and registered MFA methods from all systems.
- Rotate SSH keys, API tokens, and cloud credentials that were stored on it.
- If the device was recovered, treat it as untrusted. Do not just power it on. Image it for forensics or reimage after a decision with security; check for implants and tamper signs.
- Check for secondary access: mailbox rules, delegates, new app passwords, new OAuth grants created after the loss.

## Recover

- Issue a replacement, re-enroll, restore from sync or backup, and check the user's accounts.
- **Validation:** no sign-ins from the lost device after revocation; sessions and tokens confirmed dead; recovery keys rotated if exposed; user credentials changed; MDM shows the device retired or wiped; carrier confirms line secured.
- **Monitoring:** watch the user's accounts for several weeks for password reset attempts, phishing that uses their data, and unusual logins.
- Close the loop with a short coaching note, not a punishment. Punishing loss reports makes people report late.

## Notify

Confirm with counsel. Encryption often changes the answer.

- **Encryption and key safe harbors.** California's statute applies to encrypted data only where the key or credential was also acquired and could render the data readable ([Civ. Code 1798.82](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.82.)). HIPAA's breach rule applies to "unsecured" PHI, and HHS guidance treats properly encrypted PHI as secured as long as the key was not breached ([HHS guidance](https://www.hhs.gov/hipaa/for-professionals/breach-notification/guidance/index.html); rule at [45 CFR 164 Subpart D](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D)). Document the encryption status carefully.
- **If data was not protected:** GDPR 72 hours after awareness unless unlikely to result in a risk ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)); HIPAA within 60 calendar days of discovery, with HHS notice at the same time for 500 or more individuals; California 30 calendar days; Texas 60 days with AG notice within 30 days for 250 or more residents; New York 30 days.
- **Police:** report theft promptly; you will need the report number for insurance and sometimes for the breach file. If the theft was part of a break-in, see [physical security](physical-security.md).
- **Carrier:** for SIM swap.
- **Customers and partners:** only if their data was exposed (see [data breach](data-breach-exfiltration.md)).
- **SEC, NIS2, DORA:** rarely triggered by one lost device, but a lost executive or admin device with live access could be. Ask.

## Common mistakes

- Wiping immediately, then having no evidence of whether the data was touched.
- Locking the device but leaving existing sessions and refresh tokens alive.
- Assuming "it was encrypted" without checking status or whether it was locked.
- Forgetting the phone is an MFA device and email client at once.
- Not resetting passwords that the browser auto-fills.
- Powering on a recovered device on the corporate network.
- Waiting for the police report before acting.

## References

- [Microsoft: Revoke-MgUserSignInSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession?view=graph-powershell-1.0)
- [Microsoft Entra: Revoke user access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Microsoft Intune: Wipe devices](https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/devices-wipe)
- [Apple: Managed Lost Mode and remote wipe](https://support.apple.com/guide/security/managed-lost-mode-and-remote-wipe-secc46f3562c/web)
- [Okta: System Log event types](https://developer.okta.com/docs/reference/api/itp-et)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)
- Related: [Data breach and exfiltration](data-breach-exfiltration.md), [Account takeover](account-takeover.md), [Physical security](physical-security.md)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
