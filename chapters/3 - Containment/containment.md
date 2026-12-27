# Containment

You found the attacker. Congratulations, and also: uh oh. Containment is the phase where the adrenaline kicks in, someone says "just unplug it," and a well-meaning admin reimages the one laptop that held all your evidence. This chapter is about stopping the damage **without** destroying what you need, and **without** telling the attacker they have been caught before you are ready.

The goal of containment is narrow: **stop the attacker from doing more harm, and keep your options open.** It is not cleanup. It is not root cause. It is a tourniquet, not surgery. Eradication comes next ([Chapter 4](../4%20-%20Eradication/eradication.md)).

> **The phases loop.** Real incidents do not walk neatly from 1 to 6. In the Dynamic Incident Response (DAIR) model, Scope, Contain, Eradicate and Recover form a loop you repeat as new evidence turns up. Containment often starts while you are still scoping, and you will contain again when scoping finds a system you missed. Expect to run this chapter more than once per incident.

---

## Before you touch anything: 6 questions

Containment decisions are cheap to make and expensive to undo. Spend 10 minutes on these first. Write the answers down in your incident log.

1. **What is the attacker doing right now?** Encrypting files, copying data out, moving to new hosts, or sitting quietly? Active destruction and active exfiltration justify immediate action. Quiet access usually gives you time to plan.
2. **What do we know about scope?** If you only know about 3 hosts and the attacker owns 30, containing the 3 mostly teaches the attacker to hide the other 27.
3. **What evidence disappears when we act?** Memory, network connections, running processes, and cloud session context all vanish on isolation or reboot. See [Preserve evidence first](#preserve-evidence-first-order-of-volatility).
4. **What breaks for the business if we do this?** Ask the system owner. Do not guess. A "quick" firewall change that takes down payroll on the 15th is a bad day you caused.
5. **Can we undo it?** Every action needs a rollback. Write it down before you press enter.
6. **Who has authority to approve this?** Isolating a production server or disabling an executive account is a business decision. Get the yes from a named human and log it.

---

## Pick a containment strategy

DAIR (Joshua Wright) describes four approaches. You will often blend them.

| Strategy | What it means | Use when | Risk |
|---|---|---|---|
| **Passive** | Watch the attacker, limit damage, gather intelligence | Attacker is quiet, scope is unclear, no safety or data-destruction risk | They keep access longer. You need confident monitoring |
| **Active** | Stop attacker activity decisively | Ransomware, destruction, active exfiltration, regulatory clock | The attacker may notice and react (wipe, dig in, go loud) |
| **Adaptive** | Start light, tighten as attacker behavior dictates | Large environments, uncertain scope | Needs good telemetry and fast decisions |
| **Deceptive** | Redirect the attacker to decoys while protecting real assets | Mature teams with decoy infrastructure | Easy to get wrong, high effort |

For most teams, the honest answer is **active containment, done all at once, after you have scoped enough to hit everything you know about.**

### The "all at once" rule

This is the single most important tactical rule in this chapter:

> **Contain simultaneously, not sequentially.** If you isolate host A on Monday, reset one password on Tuesday, and block the C2 domain on Wednesday, you have given a human attacker 3 days of warning to dig in somewhere you have not looked. Prepare every action, stage the changes, get the approvals, then execute within one coordinated window.

Exceptions exist. If data is being encrypted *right now*, you cut it off first and coordinate after. Ransomware does not wait for your change window.

### Passive containment is still a decision

Watching an attacker is legitimate. It is also dangerous if you are doing it because you are afraid to make a call. If you choose passive, write down: why, for how long, what trigger flips you to active, and who agreed. "We were monitoring" is not a strategy unless you can say what you were looking for.

---

## Preserve evidence first (order of volatility)

Containment tends to destroy evidence. Isolation kills live network connections, reboots wipe memory, and disabling an account may log the attacker out and erase the session context you wanted. The standard guidance, from [RFC 3227](https://datatracker.ietf.org/doc/html/rfc3227), is to collect the most volatile data first:

1. CPU registers and cache (rarely practical)
2. Memory: running processes, network connections, loaded modules, encryption keys
3. Temporary file systems and swap
4. Disk
5. Remote logging and monitoring data
6. Physical configuration and topology
7. Archival media

In practice, for a single suspect host, that means **memory, then volatile state, then disk artifacts, then logs.** The [Cheat Sheets chapter](../7%20-%20Cheat%20Sheets/index.md#evidence-collection-order) has the exact commands.

### Isolate first or collect first?

DAIR frames this as a tradeoff, and it is. Use this decision rule:

- **You have good independent telemetry** (EDR process trees, NetFlow or VPC flow logs, NDR, DNS logs, cloud audit logs): isolate first, then collect. You will still see what the host did from outside.
- **You have little telemetry** and the live connections on the host are your best evidence of C2 and lateral movement: capture memory and connections first, then isolate. Keep this to minutes, not hours.
- **Data destruction is in progress**: isolate first. Evidence you did not save is a cost you accept to save the data you still have.

Whichever way you go, **record the time you acted and what you did.** You will want that in the timeline.

> **Warning:** Do not power off, reboot, reimage, run "cleanup" scripts, or log in with a domain admin account on a suspect host unless you have captured volatile data and made the decision on purpose. Logging in interactively with a privileged account to a compromised host can hand that account's credentials to the attacker. Use a dedicated, scoped, incident-response account, and prefer EDR remote response or a collection tool over a normal interactive logon.

---

## Containment actions, by layer

Work through these layers. You will not need all of them for every incident.

### 1. Identity and access

Identity is usually the first thing to contain, and the most often botched, because modern attackers hold *tokens*, not just passwords. Resetting a password does not necessarily kill an existing session.

**Do, in roughly this order:**

- **Prioritize by privilege.** Privileged accounts first, then service accounts, then standard users. A reset of 400 users that skips the domain admin the attacker is using is theater.
- **Reset passwords** for known-compromised accounts through your identity provider (IdP).
- **Revoke sessions and tokens**, not just passwords. In Microsoft Entra ID, the Graph `revokeSignInSessions` action invalidates refresh tokens and browser session cookies by resetting the user's `signInSessionsValidFromDateTime` ([Microsoft docs](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)). Microsoft's [Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) page covers the full sequence, including disabling the account. Read it for the caveats on access tokens that were already issued.
- **Rotate service account secrets, API keys and automation credentials** that the compromised account or host could read. If a host held a secret, assume the attacker has it.
- **Revoke OAuth grants and app consents** the compromised user approved. Attackers love a malicious app with a long-lived refresh token because it survives password resets.
- **Disable third-party integrations**: webhooks, CI/CD deploy keys, automation rules, and (increasingly) AI agent and tool connections or service principals that can reach company data. These credentials are often separate from the user's.
- **Kill active sessions** on the systems themselves: VPN sessions at the concentrator, RDP sessions on Windows (`quser`, then `logoff <ID>`), SSH sessions on Linux.
- **Step up authentication.** Move to phishing-resistant MFA for privileged access. Use conditional access to block the attacker's geography or require managed devices.
- **Check the MFA methods** on affected accounts. Attackers register their own authenticator. Remove methods you did not expect, and log what you removed.

> **Warning:** Disabling an account is the loudest possible signal to an attacker that you know about them. If you are still scoping, do not do this piecemeal. Stage the identity actions and fire them with the rest of the containment.

> **Warning:** **Do not reset KRBTGT yet.** If you suspect a Kerberos or domain-wide compromise, the KRBTGT reset (twice, with a wait between resets) is an **eradication** action with real operational risk. Microsoft's [KRBTGT reset guidance](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password) says to perform it twice and wait 10 hours between resets (the default ticket lifetime). Plan it properly in [Eradication](../4%20-%20Eradication/eradication.md).

### 2. Network

- **Quarantine VLAN or isolation segment.** Move the host to a network with no route to anything you care about, but with a path to your analysis tools.
- **Block known-bad destinations** at the firewall, proxy and DNS: C2 IPs, domains, and exfiltration endpoints from your scoping work.
- **DNS sinkhole** attacker domains to an internal host you control. Bonus: it tells you which other machines try to resolve them, which is free scoping.
- **Restrict egress.** Many networks let every server talk to the entire internet. Servers rarely need to. Default-deny outbound for the affected segment.
- **Segment east-west traffic** with host firewall rules or micro-segmentation so a compromised host cannot reach file shares, domain controllers and management interfaces.
- **Disable remote access paths** the attacker used (exposed RDP, SSH, a vulnerable VPN portal) while you work out the fix. If the front door was the vulnerability, closing it is containment.

> **Warning:** **Cloud gotcha.** Changing an AWS security group does not immediately cut established connections. Security groups track connections, and the security group keeps allowing packets on existing tracked connections until they time out. AWS's documentation says that to interrupt traffic immediately you can use a network ACL ([connection tracking docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)). Do not tell the incident commander "isolated" until you have verified it.

> **Warning:** Pulling a network cable or disabling the NIC drops every live connection. Capture `netstat`/`ss` output first if you have no other source of that data.

### 3. Host

Prefer **EDR network isolation** over physical or manual isolation. It keeps a channel open for you (most EDR products offer it; see the [Microsoft Defender for Endpoint docs](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts) for how Defender does it), and it works on a laptop sitting in a home office, where you cannot VLAN anything.

Other host-level actions:

- **Kill malicious processes**, but only after memory capture, and with care: many implants run a watchdog that respawns the process or reacts to being killed.
- **Application control.** Use AppLocker or WDAC on Windows, Gatekeeper on macOS, AppArmor or SELinux policies on Linux to block unauthorized binaries and scripts from running.
- **Disable the entry point:** turn off the vulnerable service, RDP, or the exposed management interface.
- **Remove from load balancers and autoscaling groups** (cloud), but leave the instance *running*. A stopped instance loses memory.
- **Disable the machine account** in the directory only after you have the evidence you need from that host.

> **Warning:** **Do not "clean" while containing.** Deleting the malware you can see leaves the persistence you cannot see, and it destroys the sample your analysts need. Contain now, clean in [Eradication](../4%20-%20Eradication/eradication.md).

> **Warning:** **Do not lock down the host firewall remotely without a plan.** A rule set that blocks all inbound and outbound traffic will also lock *you* out of your own remote session. Use EDR isolation, or have an out-of-band console.

### 4. Application and data

- **WAF rules** to block the exploit pattern or the attacker's IPs while you patch.
- **Database restrictions**: revoke the account the attacker used, restrict source hosts, and turn up query logging.
- **Email flow rules** to quarantine messages from compromised mailboxes, and to block forwarding rules to external addresses.
- **Service disruption** as a last resort: stop the web service, shut off an exfiltration path, take a compromised app offline. This is a business decision. Get the system owner and the incident commander to agree, in writing, in the log.

### 5. Cloud and SaaS

Cloud containment has its own rules, because you usually cannot "unplug" anything and the evidence lives in provider logs that expire.

1. **Know your demarcation.** Who is responsible for what is different for every product. Do not assume from "IaaS/PaaS/SaaS" labels. For anything below your control (hypervisor, provider network), you need the provider's security team.
2. **Contain identities first.** Disable access keys and rotate service principal credentials. See the [cloud first-look commands](../7%20-%20Cheat%20Sheets/index.md#cloud-and-saas-first-look-commands) for AWS, Azure, GCP and M365 equivalents.
3. **Quarantine, do not delete.** Move instances into an isolation security group or VPC, remove them from load balancers, **leave them running**, and snapshot the disks.
4. **Protect the evidence.** Tag assets (for example `IR-Case=NNN`), turn on termination protection, apply deletion locks, and export audit logs before retention policies roll them off.
5. **Serverless and containers.** Disable triggers, revoke the execution role, or swap the function code for a deny-and-log stub. Capture the image and configuration, because the runtime is gone in minutes.
6. **SaaS.** Reset credentials, revoke sessions and tokens, and use any "freeze" or suspend feature the platform offers. Open a case with the vendor for anything you cannot do from the admin console.

> **Warning:** **AWS temporary credentials.** Deactivating an IAM user's access key does not automatically kill temporary credentials already issued. AWS says you must also change permissions for the user or role to stop their use, and documents a deny policy keyed on `aws:TokenIssueTime` (the console's "Revoke active sessions" action applies the `AWSRevokeOlderSessions` inline policy to a role) ([AWS docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)). Temporary credentials can stay valid for hours (up to 12 for role sessions, up to 36 for `GetSessionToken`), so this matters.

### 6. Remote workers, BYOD and encrypted traffic

The "plug it into a quarantine VLAN" model dies the day the laptop is on someone's kitchen Wi-Fi.

- Use **EDR isolation** and **per-user VPN or conditional access** policies instead of network-level controls.
- For personal devices, use MDM/MAM to remove corporate data and tokens without touching personal data, and apply device-compliance requirements to corporate resources. Check privacy rules and policies with HR and Legal first.
- Plan **device recovery** for forensics (shipping, courier, on-site visit). Decide early whether you need the physical device.
- Be aware that **encrypted DNS (DoH)** and TLS can hide attacker traffic from your DNS sinkhole. If you rely on DNS blocking, confirm that browsers and tools on the affected hosts are using your resolvers.

### 7. Special cases

- **Business email compromise (BEC):** contain the *mailbox* and the *rules*. Reset credentials, revoke sessions, remove attacker-created inbox rules and forwarding, check delegate permissions, and warn the finance team about any pending payment changes. Then call your bank about recent wires. Speed matters here for recall attempts.
- **Ransomware:** isolate affected hosts and file shares immediately, disable the accounts used for the encryption, protect your backups (disconnect or lock them, and confirm they are not reachable with the compromised credentials), and preserve a sample of ransom notes and encrypted files. Think twice before rebooting encrypted hosts if keys might still be in memory. See CISA's [#StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) for a response checklist.
- **Supply chain and third-party breaches:** you often cannot touch the compromised system. Contain at the boundary: revoke the API tokens, rotate shared secrets, limit the partner's network access, and watch for outbound data sync.
- **Insider threat:** involve HR and Legal before you act. Coordinate account actions with the employment action so you are not tipping the person off early, and do not let managers "investigate" on their own.

---

## Execute containment in a coordinated window

Treat containment like a change, because that is what it is.

**The containment execution checklist:**

1. Scope summary: list every known compromised host, account, service, IP and domain. Version it.
2. Action plan: a table of action, owner, system, time, rollback, and approver.
3. Evidence plan: who is collecting memory and disk, from which hosts, and *before or after* isolation.
4. Comms plan: who gets told, and in what order. Include the help desk, because users will call.
5. Pre-stage everything: firewall rules ready to commit, scripts tested on one non-critical system, EDR isolation policies ready, accounts listed.
6. Pick a time. If it is off-hours, make sure the teams you need are awake.
7. Execute in parallel, announcing each completion in the incident channel with a timestamp.
8. Verify (next section).
9. Hold a short sync: what worked, what broke, what did we miss.

If you can only do one thing, do this: **write down every action with a timestamp and a name.** You will reconstruct the incident from that log. So will your lawyers.

### Out-of-band communications

Assume the attacker can read your email and chat if they have compromised your identity provider or mail system. Use an out-of-band channel (a separate conferencing tenant, a phone bridge, a group chat of named responders on a different platform) for containment planning, and tell people not to discuss the incident in compromised systems. This is why [Preparation](../1%20-%20Preparation/preparation.md) tells you to set up the out-of-band channel *before* you need it.

---

## Validate that containment worked

Do not declare victory because the ticket is closed. Prove it.

**Network**
- Check firewall, proxy and DNS logs for any further contact with attacker infrastructure.
- Look for **new** infrastructure: a second C2 channel appearing right after you blocked the first is the attacker telling you they have more than one door.
- Compare traffic from the contained hosts before and after, using data from *outside* the host (flow logs, NDR), since isolation severs your direct visibility.

**Hosts**
- Watch EDR for process creation on contained systems. Odd parent-child chains, new services and scheduled tasks mean persistence is still active.
- Check that isolated systems really are isolated. Try to reach them.

**Identity**
- Look for failed logins against the disabled and reset accounts, and token endpoint requests that suggest cached credentials in use.
- Watch for privilege escalation attempts from *other* accounts. If the attacker still has a foothold somewhere, they may switch identities.
- Confirm sessions are actually gone. Cloud IdPs can take minutes to propagate, and some SaaS apps cache sessions on their own schedule.

**Data**
- Look for continued large outbound transfers, cloud storage uploads, or unusual file access patterns.

If you find continued activity, you are back in **Scope**. That is the loop working as designed, not a failure.

---

## Common containment mistakes

- **Moving too slowly because of perfectionism.** The attacker is not waiting for your change advisory board.
- **Moving too fast and piecemeal.** Burning the one machine you know about while the attacker owns the rest.
- **Resetting passwords but not revoking tokens.** Attackers keep going on refresh tokens, API keys and OAuth grants.
- **Forgetting service accounts and non-human identities.** They tend to have the broadest access and the weakest monitoring.
- **Rebooting or reimaging to "be safe."** That is a destructive act. Capture first.
- **Trusting a status light that says "isolated."** Test it.
- **Skipping the log.** If it is not written down, you will argue about it in the lessons learned meeting.
- **Using compromised channels for planning.** Same reason you do not plan the bank heist response in the bank's lobby.
- **No rollback plan.** Containment that cannot be undone becomes its own outage.
- **Ignoring the business.** If the CFO learns about the outage from the help desk, your next containment will be harder to approve.

---

## Document and communicate

For every containment action, record: **what, when (with timezone), who did it, who approved it, which systems and accounts, why, and how to roll back.** Also record the business impact: affected functions, estimated users, and workarounds.

Then tell people, tailored to the audience:

- **Executives:** business impact, risk reduction, what you need from them, next update time.
- **Technical teams:** exact actions, indicators to block, and what to watch for.
- **Users:** what is down, what to do instead, whom to call, and (if relevant) what *not* to do (for example "do not reboot your laptop").
- **Legal, compliance, communications:** what was affected, data types at risk, and the evidence timeline. They need this for deadlines you may not know about. See the [templates in Cheat Sheets](../7%20-%20Cheat%20Sheets/index.md#communication-templates).

When containment is validated and documented, hand off to [Eradication](../4%20-%20Eradication/eradication.md) with: the evidence inventory, the compromised-system list, the IOCs, the open scoping questions, and a draft recovery order.

---

## Quick reference: contain, in 1 page

| Step | Question | Done |
|---|---|---|
| 1 | Is data being destroyed or stolen right now? If yes, act first | ☐ |
| 2 | Strategy chosen and approved (passive, active, adaptive, deceptive) | ☐ |
| 3 | Volatile evidence captured, or knowingly traded away | ☐ |
| 4 | Identity actions staged: resets, token revocation, keys, consents | ☐ |
| 5 | Network actions staged: isolation, blocks, sinkholes, egress | ☐ |
| 6 | Host actions staged: EDR isolation, app control | ☐ |
| 7 | Cloud and SaaS actions staged; logs exported | ☐ |
| 8 | Rollback plan for every action | ☐ |
| 9 | Out-of-band comms confirmed | ☐ |
| 10 | Executed in one window; timestamps logged | ☐ |
| 11 | Validated from outside the host; new activity triggers re-scope | ☐ |
| 12 | Handoff package ready for eradication | ☐ |

---

## References

- Joshua Wright, [*Dynamic Incident Response*](https://dynamicincidentresponse.com) (CC BY 4.0): Contain activity and Response Actions Loop. The strategy types, simultaneous-containment principle and validation approach in this chapter are adapted from his framework, written here in my own words.
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), Incident Response Recommendations and Considerations for Cybersecurity Risk Management
- [CISA Federal Government Cybersecurity Incident and Vulnerability Response Playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks)
- [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://datatracker.ietf.org/doc/html/rfc3227)
- [Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [AWS: Disabling permissions for temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html)
- [AWS: Revoking IAM role temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)
- [AWS: Security group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
