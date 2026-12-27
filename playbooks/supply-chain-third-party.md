# Supply Chain and Third-Party Compromise

> Use this playbook when a vendor, service provider, software package, build pipeline, or integration you depend on is compromised, or when you are told it might be. The attacker is not necessarily in your network yet, but they may have a trusted path into it.

You do not control the other side's investigation. You control your exposure: what the third party can reach, what you gave them, and what you ran from them.

## Signs you have this

- A vendor, MSP, or SaaS provider notifies you of a breach, or you read about it in the news or a CISA advisory.
- A package, library, container image, plugin, browser extension, or CI action you use is reported compromised.
- A signed update makes new network connections, starts new processes, or adds persistence.
- A vendor account in your environment acts out of pattern: new geography, odd hours, bulk API calls.
- Your data shows up somewhere that only a vendor had it.
- Your build pipeline changes without a matching commit, or build outputs differ between rebuilds.
- Your customers report that something from your product is malicious (you are the supplier).

## First 60 minutes

1. **Name the third party and component:** vendor, product, version, use, relationship owner.
2. **Get the vendor's facts in writing:** what happened, time window, affected versions or customers, indicators of compromise (IOCs), and what they need from you. Ask for a named technical contact and a fixed update time.
3. **Inventory your exposure.** Use asset lists, SBOMs (software bills of materials), manifests, lockfiles, and container registries to find where the affected version runs. Search code repos and build logs too.
4. **List every access the vendor has:** SSO apps, OAuth grants, API keys, VPN or jump host access, service accounts, remote management agents, shared mailboxes, data feeds, firewall rules.
5. **List every secret you gave them or their software can read:** CI variables, cloud credentials, certificates, API tokens.
6. **Hunt for the vendor's IOCs** in EDR, DNS, proxy, and cloud logs over the whole window, not just since the notice.
7. **Preserve the affected software** before removal: installer, package, image digest, config, logs.
8. **Decide whether to isolate** the integration, not necessarily the whole vendor relationship. See [Contain](#contain).
9. **Start legal and contract review:** controller or processor roles, and what the contract says on notice, audit, and cost.
10. **Open an incident bridge** with the service's business owners. Supply chain incidents often hit business continuity first.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Vendor notice, advisory, IOCs | Their view of the window and indicators | Save the original message and any updates | Advisories get edited. Archive every version. |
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
- **Is the vendor still compromised?** Ask, and get the answer in writing.
- **Are fourth parties** (the vendor's vendors) involved?

Pivots: search build logs for the compromised action or package name and for environment dumps. Search your identity provider for vendor service principals and list their recent grants. Check whether release artifacts you shipped were built in the affected period and whether their hashes match a clean rebuild.

Real example: in March 2025 the `tj-actions/changed-files` GitHub Action was compromised and printed runner secrets into workflow logs. The response was to audit runs in the affected window and rotate exposed secrets ([Semgrep write-up](https://semgrep.dev/blog/2025/popular-github-action-tj-actionschanged-files-is-compromised/)). Pin third-party actions to full commit SHAs so a moved tag cannot change what runs.

## Contain

> **Warning:** Capture before removal. Uninstalling a bad update or deleting a package can erase the artifact and its logs. Also, if the attacker is abusing vendor access to you, a sudden partial block can make them burn other footholds. If harm is not immediate, plan, then cut everything at once.

- Disable or restrict vendor accounts, API keys, OAuth grants, VPN and jump host paths. Suspend rather than delete, so you keep logs.
- Block vendor IOCs at DNS, proxy, and firewall.
- Freeze updates from the vendor and pin to the last known-good version, after checking it predates the window.
- Pause deployments from affected pipelines. Rebuild runners from clean images.
- Rotate secrets the component could read, starting with cloud and production access.
- If a vendor system holds your data, request an export lock or deletion, and ask for the access log.

## Eradicate

- Remove or replace the compromised component with a verified clean version, or an alternative.
- Rebuild affected hosts and build agents rather than cleaning them if the component ran with high privilege.
- Re-run builds from a verified clean state and compare hashes. Re-sign if you rotated signing keys.
- Rotate or revoke again after clean-up; secrets can leak during eradication.
- Re-hunt for attacker persistence in your environment: new accounts, tokens, scheduled tasks, cloud IAM users, webhooks.

## Recover

- Re-enable vendor access with least privilege, scoped tokens, and IP restrictions. Add MFA where the integration supports it.
- **Validation:** the component is gone or replaced everywhere (fresh inventory scan); no vendor IOCs in logs after remediation; secrets rotated and old ones confirmed dead; build outputs reproducible or verified.
- **Monitoring:** alert on vendor service account activity outside its pattern. For several weeks, watch for reuse of leaked secrets and for phishing that uses stolen contact data.
- Add the vendor to your tiering process: criticality, data access, incident-notice clause, exit plan.

## Notify

Confirm with counsel. Check contracts first: your vendor agreements and your customer agreements may require shorter notice than the law does.

- **GDPR:** a processor must tell the controller "without undue delay" after becoming aware of a breach. The controller's 72 hour clock to the supervisory authority starts when the controller is aware ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)). If the vendor was slow, discuss with counsel when you became aware.
- **HIPAA:** a business associate must notify the covered entity following discovery of a breach ([45 CFR 164.410](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D)). Individual notice is due no later than 60 calendar days after discovery. Your BAA may set a shorter period.
- **NYDFS:** a cybersecurity incident at a third-party service provider counts toward the 72 hour notice if it meets the definition ([23 NYCRR 500.17](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.17)).
- **NIS2 / DORA:** supply chain security is a named duty under NIS2 Art. 21, and significant incidents have 24 hour, 72 hour, and one month reports ([Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html)). DORA major ICT incidents involving a provider: initial notice within 4 hours of classification and no later than 24 hours from awareness; intermediate 72 hours after the initial notice; final within one month after the intermediate report ([Delegated Reg. 2025/301](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng)).
- **SEC 8-K Item 1.05:** a third-party incident can be material to you. The deadline is 4 business days from the determination.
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
- Accepting "no customer data affected" without written evidence.

## References

- [CISA: Software Bill of Materials](https://www.cisa.gov/sbom)
- [NIST SP 800-161 Rev. 1: Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [MITRE ATT&CK: Supply Chain Compromise (T1195)](https://attack.mitre.org/techniques/T1195/)
- [Semgrep: tj-actions/changed-files compromise](https://semgrep.dev/blog/2025/popular-github-action-tj-actionschanged-files-is-compromised/)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com), chapter "Case Study: Supply Chain Calamity" (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
