# Supply Chain and Third-Party Compromise

> Use this playbook when a vendor, service provider, software package, build pipeline, or integration you depend on is compromised, or when you are told it might be. The attacker is not necessarily in your network yet, but they may have a trusted path into it.

You will not control the investigation of the other side. What you control is your exposure: what that third party can reach in your environment, what you gave them, and what you ran from them.

## Signs you have this

- A vendor, MSP, or SaaS provider notifies you of a breach, or you read about it in the news or a CISA advisory.
- A package, library, container image, plugin, browser extension, or CI action you use is reported compromised.
- A signed update behaves unexpectedly: new network connections, new processes, new persistence.
- A vendor account in your environment does something out of pattern: new geography, odd hours, bulk API calls.
- Your data shows up somewhere that only a vendor had it.
- Your build pipeline changes without a matching commit, or build outputs differ between rebuilds.
- Customers of yours report that something coming from your product is malicious (you are the supplier).

## First 60 minutes

1. **Name the third party and the component.** Vendor, product, version, how it is used, who owns the relationship.
2. **Get the vendor's facts in writing:** what happened, the time window, which versions or customers, IOCs, and what they need from you. Ask for a named technical contact and a recurring update time.
3. **Inventory your exposure.** Use your asset list, SBOMs, package manifests, lockfiles, and container registries to find where the affected version runs. Search code repos and build logs too.
4. **List every access the vendor has to you:** SSO apps, OAuth grants, API keys, VPN or jump host access, service accounts, remote management agents, shared mailboxes, data feeds, firewall rules.
5. **List every secret you gave them or that their software can read:** CI variables, cloud credentials, certificates, API tokens.
6. **Hunt for the vendor's IOCs** across EDR, DNS, proxy, and cloud logs for the whole window, not just since the notice.
7. **Preserve evidence of the affected software** before you remove it: the installer, package, container image digest, config, and relevant logs.
8. **Decide on isolation** of the integration (not necessarily the whole vendor relationship). See Contain.
9. **Start the legal and contract review:** who is controller or processor, what the contract says about notice, audit, and cost.
10. **Open an incident bridge** with the business owners of the affected service. Supply chain incidents often hit business continuity first.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Vendor notice, advisory, IOCs | Their view of the window and indicators | Save the original message and any updates | Advisories get edited. Archive each version. |
| SBOMs, lockfiles, package manifests | Where the component is used | Repo search, dependency scanners, registry queries | Only as good as your inventory. |
| Software artifacts | Exact binary or package you ran | Copy installer or image; record hash and digest | Registries may delete tags. Pull the digest now. |
| CI/CD logs and run history | What ran, with which secrets, when | CI provider logs; for GitHub Actions, workflow run logs and the org audit log | Logs expire. Export. |
| EDR, DNS, proxy logs | Callbacks to attacker infrastructure | Search for vendor IOCs over the full window | Short windows are common. |
| IdP and cloud audit logs | Vendor account and token activity | Entra sign-in and audit logs; Okta System Log; AWS CloudTrail | Check retention tier. |
| Vendor-facing network logs | Connections from vendor IPs, jump hosts | Firewall, VPN, bastion logs | Often short. |
| Contracts, security addenda | Notice duties, audit rights, liability | Procurement, legal | n/a |

## Scope

- **Were you running the affected version, and when?** Exact window, exact hosts.
- **Did the compromised component execute with privileges?** Where, and with which credentials?
- **Did the vendor have live access to your data or network** during their compromise window? What did that identity touch?
- **Which secrets were exposed** to the component or to build logs?
- **Did bad code reach your customers** through your own releases?
- **Is the vendor still compromised?** Ask. Vendors often do not know.
- **Are there fourth parties** (the vendor's vendors) in the chain?

Pivots: search build logs for the compromised action or package name and for environment dumps. Search your IdP for vendor-associated service principals and list their recent grants. Check whether any release artifacts you shipped were built during the affected period, and whether their hashes match a clean rebuild.

A real-world pattern: in March 2025 the `tj-actions/changed-files` GitHub Action was compromised so that it printed runner secrets into workflow logs. The response was to audit runs in the affected window and rotate any exposed secrets ([Semgrep write-up](https://semgrep.dev/blog/2025/popular-github-action-tj-actionschanged-files-is-compromised/)). Pin third-party actions to full commit SHAs so a moved tag cannot change what runs.

## Contain

- **Capture before removal.** Uninstalling a bad update or deleting a package can erase the artifact and its logs. Copy first.
- **Do not alert the vendor's attacker.** If vendor access to you is being abused, a sudden block can cause the attacker to burn other footholds. If harm is not immediate, plan and then cut everything at once.
- Disable or restrict vendor accounts, API keys, OAuth grants, VPN and jump host paths. Prefer suspending to deleting, so you retain logs.
- Block vendor IOCs at DNS, proxy, and firewall.
- Freeze updates from the affected vendor and pin to the last known-good version, but check that "known good" predates the window.
- Pause deployments from affected pipelines. Rebuild runners from clean images.
- Rotate secrets that the component could read. Start with the ones that grant cloud or production access.
- If a vendor system holds your data, request deletion or a lock on exports, and ask for the log of who accessed it.

## Eradicate

- Remove or replace the compromised component with a verified clean version, or an alternative.
- Rebuild affected hosts and build agents rather than cleaning them, if the component ran with high privilege.
- Re-run builds from a verified clean state and compare hashes. Re-sign if you rotated signing keys.
- Rotate or revoke again after the clean-up, because secrets can leak during eradication.
- Re-hunt for attacker persistence in your environment: new accounts, tokens, scheduled tasks, cloud IAM users, webhooks.

## Recover

- Re-enable vendor access with least privilege, scoped tokens, and IP restrictions. Add MFA where the integration supports it.
- **Validation:** the affected component absent or replaced everywhere (verify with a fresh inventory scan); no vendor IOCs in logs after remediation; secrets rotated and old ones confirmed dead; build outputs reproducible or verified.
- **Monitoring:** alert on vendor service account activity outside its normal pattern; watch for reuse of leaked secrets for several weeks; watch for follow-on phishing that uses stolen contact data.
- Add the vendor to your tiering process: criticality, data access, contract incident-notice clause, and an exit plan.

## Notify

Confirm with counsel. Check contracts first: your vendor agreements and your customer agreements may require shorter notice than the law does.

- **GDPR:** a processor must tell the controller "without undue delay" after becoming aware of a breach. The controller's 72 hour clock to the supervisory authority starts when the controller is aware ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)). Argue with counsel about when you became aware if the vendor was slow.
- **HIPAA:** a business associate must notify the covered entity following discovery of a breach ([45 CFR 164.410](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D)). Individual notice is due no later than 60 calendar days after discovery. Your BAA may set a shorter period.
- **NYDFS:** a cybersecurity incident at a third-party service provider counts toward the 72 hour notice if it meets the definition ([23 NYCRR 500.17](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.17)).
- **NIS2 / DORA:** supply chain security is a named duty under NIS2 Art. 21, and significant incidents have 24 hour, 72 hour, and one month reports ([Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html)). DORA major ICT incidents involving a provider: initial notice within 4 hours of classification and no later than 24 hours from awareness; intermediate 72 hours after the initial notice; final within one month after the intermediate report ([Delegated Reg. 2025/301](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng)).
- **SEC 8-K Item 1.05:** a third-party incident can be material to you. 4 business days from the determination.
- **State breach laws:** deadlines such as California 30 calendar days and New York 30 days run from your discovery; counsel decides who sends the notices when a vendor holds the data.
- **CIRCIA:** not yet in force. Voluntary reports to [CISA](https://www.cisa.gov/report) are encouraged.
- **Your customers:** if bad code reached them, they need to know fast, with indicators and fix guidance.

## Common mistakes

- Waiting for the vendor's full report before checking your own logs.
- Searching only for the vendor's IOCs from the notice date instead of the whole exposure window.
- Pinning to "the previous version" without confirming it was clean.
- Deleting the package or vendor account (and its logs) before capturing it.
- Rotating only the secret the vendor mentioned.
- Forgetting build pipelines and developer laptops.
- Taking the vendor's "no customer data affected" at face value without written evidence.

## References

- [CISA: Software Bill of Materials](https://www.cisa.gov/sbom)
- [NIST SP 800-161 Rev. 1: Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [MITRE ATT&CK: Supply Chain Compromise (T1195)](https://attack.mitre.org/techniques/T1195/)
- [Semgrep: tj-actions/changed-files compromise](https://semgrep.dev/blog/2025/popular-github-action-tj-actionschanged-files-is-compromised/)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com), chapter "Case Study: Supply Chain Calamity" (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
