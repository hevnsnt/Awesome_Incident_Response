# Eradication

Containment stopped the bleeding. Now you have to find out *why the patient was bleeding* and make sure the wound does not reopen on Thursday.

Eradication is where you remove the attacker's access for good: the malware, the persistence, the stolen credentials, the backdoor accounts, and (the one everyone forgets) **the hole they came in through.** If you remove the implant but leave the unpatched VPN appliance, congratulations, you have just scheduled a rematch.

> **The phases loop.** In the Dynamic Incident Response (DAIR) model, eradication is not a one-way door after containment. It feeds scoping. Every persistence mechanism you find tells you something about where else to look, and every new system you find sends you back to contain it. Eradicate, learn, re-scope, repeat, until a full pass turns up nothing new.

---

## What "eradicated" actually means

You are done with this phase only when you can honestly say all 5 of these:

1. **We know how they got in** (root cause), or we have documented that we cannot know and accepted the risk.
2. **We found every foothold we are going to find**, across hosts, identities, cloud and SaaS.
3. **We removed or rebuilt** every compromised system, and removed every persistence mechanism.
4. **We invalidated every credential and token** the attacker could have touched.
5. **We closed the entry point** and the other holes we found on the way.

"The antivirus said clean" is not on that list.

---

## Step 1: Investigate enough to eradicate

You do not need a full forensic report to eradicate. You need answers to a short list of questions. DAIR calls this a short-form investigation: just enough analysis to drive removal and prevent reinfection, not the complete academic autopsy.

**Questions to answer:**

- **Initial access:** phishing, exposed service, stolen credentials, supply chain, insider?
- **Persistence:** what did they install or change so they can come back?
- **Privilege:** which accounts did they use, steal or create? Did they reach domain admin, cloud admin, or the identity provider?
- **Movement:** which systems did they touch, and how?
- **Tools:** custom malware, commodity tools, or legitimate admin tools used maliciously?
- **Data:** what did they access or take? (That answer drives [notification](../7%20-%20Cheat%20Sheets/index.md#communication-templates), not just eradication.)

**Where the answers live:**

| Source | What it tells you |
|---|---|
| Authentication logs (IdP, AD, VPN) | Which accounts, from where, and when |
| EDR telemetry and process trees | What ran, what spawned it, what it connected to |
| Command-line and PowerShell logging | Exact attacker commands (often a goldmine) |
| Memory images | Injected code, fileless malware, network connections, credentials in memory |
| Disk artifacts (Prefetch, Amcache, ShimCache, MFT, browser history) | What executed and when |
| Network and DNS logs, flow data | C2, lateral movement, exfiltration |
| Cloud audit logs | API calls, new identities, role changes |
| Email and mailbox audit logs | Phishing delivery, forwarding rules, BEC activity |

See the [Cheat Sheets](../7%20-%20Cheat%20Sheets/index.md) for first-look commands on every major platform.

> ⚠️ **Work on copies.** Analyze memory dumps and disk images, not the live suspect host. Every command you run on a live system changes it, and anything you run as a privileged user on a compromised host exposes that credential.

> ⚠️ **Malware handling.** Detonating a sample on your corporate network, or uploading it to a public sandbox, can alert the attacker (many actors monitor for their own hashes) and can leak internal names and paths embedded in the sample. Check your policy, and use an isolated analysis environment.

### Tag each finding as a loop trigger

Anything you find that is not on your scope list (a new IP, a new account, a host that talked to the C2) goes **back to scoping**, and probably back to containment. That is not scope creep. It is the point.

---

## Step 2: Find the root cause

Root cause analysis is how you stop the attacker from walking back in the front door. It is also what your executives and, frankly, your insurer will ask first.

**Ask "what had to be true for this to work?"** and keep asking:

- The attacker used a stolen VPN password. *Why did a stolen password work?* No MFA. *Why no MFA?* Legacy exception for a contractor group. *Why was the exception never reviewed?* No owner.
- The attacker exploited a public web app. *Which vulnerability? Was it known? Was a patch available? Why was it not applied? Was the system even in the asset inventory?*

Stay on facts. If you do not have evidence for a cause, label it "hypothesis" in your notes. A wrong root cause is worse than no root cause, because it makes people feel safe.

Distinguish between:
- **Initial access vector** (the technical way in),
- **Enabling conditions** (missing control, bad config, missing log), and
- **Detection gap** (why you did not see it sooner). This one feeds [Lessons Learned](../6%20-%20Lessons%20Learned/lessonslearned.md).

---

## Step 3: Remove persistence

Attackers who have been in for more than a day almost always leave a way back. Persistence is a whole [ATT&CK tactic (TA0003)](https://attack.mitre.org/tactics/TA0003/) for a reason. Check every place on this list, on every compromised system, and use what you learned in Step 1 to prioritize.

**Hunt before you delete.** Deleting a persistence item you found before you know the full set tells the attacker you are on to them and may trigger a cleanup or a fallback implant. Collect the list, document each item with hashes and timestamps, then remove everything in one pass.

### Windows

| Mechanism | Where to look |
|---|---|
| Registry Run/RunOnce keys | `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`, `HKCU\...\Run`, and the `RunOnce` keys |
| Scheduled tasks | `Get-ScheduledTask`, `C:\Windows\System32\Tasks` |
| Services | `Get-CimInstance Win32_Service` (look at `PathName` and `StartName`) |
| Startup folders | `shell:startup` and `shell:common startup` |
| WMI event subscriptions | `root\subscription`: EventFilter, EventConsumer, FilterToConsumerBinding |
| DLL hijacking, COM hijacking | Unsigned DLLs in odd places, `HKCU\Software\Classes\CLSID` entries |
| New local users and admin group members | `Get-LocalUser`, `Get-LocalGroupMember Administrators` |
| Golden/silver tickets, DCSync rights | See Step 4 |

Sysinternals **Autoruns** (`autorunsc`) covers most of the autostart locations in one pass. Microsoft documents the command line on the [Autoruns page](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns). Compare output against a known-good baseline from a clean build of the same image.

### Linux

- **Cron and timers:** `/etc/crontab`, `/etc/cron.*`, `/var/spool/cron`, per-user crontabs, and `systemctl list-timers --all`.
- **systemd units:** unusual `.service` files in `/etc/systemd/system`, `/usr/lib/systemd/system` and user unit directories.
- **SSH:** every `authorized_keys` file for every user (especially `root`), plus `sshd_config` changes.
- **Shell and login hooks:** `.bashrc`, `.profile`, `/etc/profile.d/`, `/etc/rc.local`.
- **Library preloading:** `/etc/ld.so.preload` and `LD_PRELOAD` in service environments. Rootkit-style persistence.
- **Accounts:** new UID 0 users, new sudoers entries, changed shells.
- **Binaries:** changed system binaries. `rpm -Va` (RPM systems) or `debsums -c` (Debian family, if installed) will list modified package files. Note this only helps against files the package manager knows about.
- **Containers:** malicious images, privileged containers, mounted host paths, and exposed Docker sockets.

### macOS

- **LaunchAgents and LaunchDaemons:** `/Library/LaunchDaemons`, `/Library/LaunchAgents`, `~/Library/LaunchAgents`, and `/System/Library` (should not change).
- **Login and background items:** `sudo sfltool dumpbtm` dumps the Background Task Management database on macOS 13 and later.
- **System extensions and configuration profiles:** `systemextensionsctl list`, plus any unexpected MDM profile.
- **Shell profile files, cron, `at` jobs, and periodic scripts.**
- **Browser extensions and TCC permission grants** for unexpected apps.

### Cloud and SaaS

Cloud persistence is more dangerous than the host kind, because it survives a full rebuild of every server.

- **IAM:** new users, new access keys on existing users, new roles, **modified role trust policies** (a role trusting an attacker's account is a classic), new inline policies, and federation providers.
- **Azure/Entra:** new app registrations and service principals, new client secrets or certificates on existing apps, OAuth consent grants, new federated domains, new Conditional Access exclusions, new MFA methods, and Global Admin changes.
- **GCP:** new service accounts and service account keys, changed IAM bindings, new workload identity pools.
- **Compute:** new instances, new images or AMIs, startup scripts, user-data changes, and serverless functions or schedulers you do not recognize.
- **Storage and CI/CD:** public buckets, new deploy keys, new pipeline secrets, modified build scripts.
- **M365:** mailbox inbox rules, forwarding addresses, transport rules, delegate access, and OAuth apps with mail or file scopes.

---

## Step 4: Fix identities and credentials

This is the step most responders under-do. The attacker's best persistence is *your* credentials.

**Rule 1: Assume anything the attacker could read, they read.** That includes passwords in memory on compromised hosts, secrets in scripts and config files, cached browser sessions, and tokens.

### Order of operations

1. **Privileged accounts first**, then service accounts, then standard users.
2. **Reset passwords**, then **revoke sessions and refresh tokens**. Do the second part. Always. See the [Containment chapter](../3%20-%20Containment/containment.md#1-identity-and-access) and [Microsoft's guidance](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access).
3. **Rotate secrets** that sat on compromised systems: API keys, database passwords, certificates and private keys, SSH keys, cloud access keys, signing keys, and CI/CD secrets.
4. **Review and remove MFA methods** the attacker may have registered.
5. **Review privileged group membership and delegations**, and remove what should not be there.

### If Active Directory was compromised

If the attacker had domain admin, or you cannot prove they did not, plan for these:

- **Reset all privileged and service account passwords.** Long, random, and unique. Prefer group managed service accounts (gMSA) where you can.
- **Reset the KRBTGT account password twice.** Microsoft's [procedure](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password) says to do it twice, and wait 10 hours between resets by default (the maximum ticket lifetime) to limit disruption. This kills forged Kerberos tickets ("golden tickets"). Plan it, announce it, and watch for broken authentication afterward.
- **Reset domain controller machine account passwords** and **inter-forest trust passwords** if there is any sign of trust abuse.
- **Audit for DCSync-capable accounts** (replication rights), delegation settings (especially unconstrained delegation), AdminSDHolder changes, GPO changes, and unexpected certificate templates or CA changes.
- **Rebuild, do not clean, domain controllers** if you have strong evidence they were compromised at the OS level.

> ⚠️ **KRBTGT reset breaks things if rushed.** It is a real change with a real blast radius. Test the process, coordinate with the directory team, and never do both resets back-to-back.

> ⚠️ **Do not reset in the open while scoping is incomplete.** If the attacker still has a path to the credentials you just reset (a keylogger, a live implant on an admin workstation), the new password goes straight to them. Reset **after** the systems used to administer are clean.

### Hybrid and cloud identity

- Review Entra Connect (or equivalent sync) servers and service accounts. They are Tier 0, and attackers know it.
- Review federation settings, token-signing certificates and trust relationships. If the token-signing key could have been stolen, you rotate it.
- Review all app registrations, enterprise apps and consent grants.
- Expand token revocation to **every** account in the expanded scope, not just the ones in the first alert.
- For AWS, Azure and GCP, rotate any long-lived keys, replace them with short-lived credentials where possible, and verify that old keys are really inactive (not just unused).

---

## Step 5: Clean or rebuild?

The least fun question, and the one with the most arguments.

| Approach | When it works | Risk |
|---|---|---|
| **Targeted removal** | Commodity malware, well-understood, one system, strong confidence in the artifact list | You miss something. Hard to prove a negative |
| **Rebuild from known-good image** | Attacker had admin or root, unknown tools, rootkit or firmware suspected, domain controllers, high-value systems | Takes longer, needs good images and config management |
| **Replace infrastructure** | Cloud workloads, containers, anything declared as code | Needs trustworthy IaC and clean pipelines |

**Default to rebuild** for anything where the attacker had administrative control. It is slower on the first day and faster over the next month, and it is much easier to defend in front of an auditor.

**Rebuild checklist:**

1. **Image the system first** (disk and memory), unless you already have what you need. Rebuilding destroys evidence.
2. Build from **trusted media or a golden image** that predates the compromise, and verify its integrity.
3. Apply patches **before** it touches the production network.
4. Restore data only after **checking it for attacker artifacts**. Web shells in restored `wwwroot` and malicious macros in restored documents are real things.
5. Do not restore configuration blindly from the compromised system. Review it.
6. Rotate every secret the system held.
7. Re-enroll in EDR, logging and config management **before** it goes live.

> ⚠️ **Backups can be infected.** If the attacker was in your environment for weeks, your latest backups may contain their tools. Check the backup date against your best estimate of initial access. Test restores in an isolated network.

---

## Step 6: Fix the vulnerability

The attacker got in somehow. Fix that, and the things next to it.

1. **Patch the exploited vulnerability** on every affected system. Check that the patch actually applied. Do not trust the deployment report.
2. **Look for the same flaw elsewhere.** Same product, same config, same pattern.
3. **For things you cannot patch**: isolate, put a WAF or proxy in front, restrict access to known sources, add compensating monitoring, and set a retirement date. Write the exception down with an owner.
4. **Fix the enabling conditions**: missing MFA, exposed management interfaces, default credentials, overly permissive roles, missing logging.
5. **Run a targeted vulnerability scan** against the affected segment.
6. **Review external attack surface.** The thing you forgot you had exposed is the thing they find.

---

## Step 7: The hard cases

### Living off the land (LOTL)

When the attacker uses PowerShell, WMI, PsExec, `certutil`, `bitsadmin`, and similar tools already on the system, there is no "malware" to delete. Eradication becomes: find every account, scheduled task, remote session and credential they used, and make that path unavailable. Command-line logging is your best friend here. If you did not have it turned on, that goes in the [lessons learned](../6%20-%20Lessons%20Learned/lessonslearned.md).

### Fileless malware

If the implant lives in memory or in the registry or WMI repository, removal by file deletion fails. Rebooting may clear in-memory code, but not what reloads it. Find the loader (the persistence from Step 3), then rebuild or reboot after the loader is gone.

### Legitimate remote access tools

Attackers install real, signed remote tools (RMM tools, remote desktop software, tunneling utilities) because they look like IT. Inventory every remote access tool in your environment, and treat any one that is not in your approved list as hostile. Then block it by policy so it stays gone.

### Cross-trust persistence

Cloud tenants, partner connections, federated identity, and managed service providers can carry the attacker across boundaries you thought were walls. Eradicate on **both** sides: your tenant, your partner's, and the trust between them.

### Insider and BEC cases

For BEC, eradication is mostly mailbox and identity cleanup: rules, forwarding, delegates, OAuth apps, MFA methods, and checking for related accounts. For insiders, work with HR and Legal on timing, account actions and evidence handling before you remove access.

---

## Step 8: Validate eradication

You do not get to say "eradicated" without proof. Validation is partly testing and partly waiting.

**Technical checks:**

- Re-run your persistence hunt on every previously affected system and compare with the baseline. Nothing new, nothing missing.
- Sweep the **entire** estate for your IOCs (hashes, domains, IPs, filenames, registry keys, mutexes, user agents), not only the hosts you already know about. EDR and SIEM searches do this in minutes.
- Confirm **no outbound contact** with attacker infrastructure. Watch DNS and proxy logs for the C2 names and IPs, and watch for new ones.
- Confirm credential resets and token revocations **took effect** (look for failed authentications with old credentials and confirm no successful ones).
- Confirm the patch or fix is in place and the vulnerable service responds as fixed. Test it, do not assume.
- Check that logging and EDR are active on rebuilt systems.

**Behavioral checks (the waiting part):**

- Turn on **enhanced monitoring** for the affected systems, accounts and network segments. Write detection rules from what you learned (the attacker's actual commands, tools and infrastructure), and test them.
- Keep an eye out for the attacker's *return*: new logins from similar infrastructure, re-use of old tools, phishing aimed at the same people. Attackers do come back, especially when they did not get what they wanted.

If anything fires, you are back in the loop: scope, contain, eradicate. This is normal. Mention it calmly to leadership before it happens.

---

## Step 9: Document

Eradication produces a lot of decisions that someone will question later. Record:

- **Findings:** root cause, persistence mechanisms, tools, accounts, IOCs (with hashes and timestamps).
- **Actions:** what was removed, rebuilt, reset or patched, by whom, and when. Include things you decided *not* to do and why.
- **Residual risk:** what you could not fix, what you accepted, who approved it.
- **IOC and detection package:** hand your IOCs and detections to the SOC, and (if appropriate and approved by Legal) to your sharing community or ISAC.
- **Status for stakeholders:** plain-language summary for executives, with what is done, what is left, and when you will know more.

Then hand off to [Recovery](../5%20-%20Recovery/recovery.md) with a list of systems cleared for restoration, what monitoring must be in place first, and what is still open.

---

## Common eradication mistakes

- **Eradicating before scoping is done.** You will remove the foothold you know about and keep the 3 you do not.
- **Piecemeal removal.** Removing items as you find them teaches the attacker to hide. Collect, then remove in one pass.
- **Forgetting the entry point.** Cleaning without patching is a rental agreement.
- **Resetting passwords on a system the attacker still controls.**
- **Ignoring tokens, keys and OAuth grants.**
- **Trusting AV verdicts and "no detections" as proof.** Absence of evidence from tools that missed it the first time is weak.
- **Cleaning instead of rebuilding** to save a weekend, then losing the next 3 months.
- **Restoring from infected backups or restoring web content unchecked.**
- **Declaring victory without monitoring.** The attacker is patient. You need to be as well.
- **Deleting evidence in the cleanup.** Image first. Always.

---

## Quick reference: eradicate, in 1 page

| Step | Question | Done |
|---|---|---|
| 1 | Short-form investigation answered the 6 questions | ☐ |
| 2 | Root cause identified, or unknown with documented acceptance | ☐ |
| 3 | Persistence inventoried on every affected system, all platforms | ☐ |
| 4 | Credentials, keys, tokens and MFA methods remediated in the right order | ☐ |
| 5 | AD/IdP steps decided (KRBTGT x2, trusts, delegation, federation) | ☐ |
| 6 | Clean vs rebuild decided per system; images taken first | ☐ |
| 7 | Exploited vulnerability patched everywhere; enabling conditions fixed | ☐ |
| 8 | Removal executed in one coordinated pass | ☐ |
| 9 | IOC sweep across the whole estate, with nothing new | ☐ |
| 10 | Enhanced monitoring and incident-specific detections live | ☐ |
| 11 | Documentation and handoff to recovery complete | ☐ |

---

## References

- Joshua Wright, [*Dynamic Incident Response*](https://dynamicincidentresponse.com) (CC BY 4.0): Eradicate activity and Response Actions Loop. The short-form investigation idea, the order of identity remediation and the validation approach here are adapted from his framework and rewritten in my own words.
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK: Persistence (TA0003)](https://attack.mitre.org/tactics/TA0003/)
- [MITRE ATT&CK: Clear Windows Event Logs (T1070.001)](https://attack.mitre.org/techniques/T1070/001/)
- [Microsoft: Reset the KRBTGT password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)
- [Microsoft: Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Microsoft: Compromised and malicious applications investigation](https://learn.microsoft.com/en-us/security/compass/incident-response-playbook-compromised-malicious-app)
- [Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)
- [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
