# Leaked Secrets and CI/CD Compromise

> Use this when a credential, API key, token or private key has been exposed (public repo, paste site, log, container image, chat) or when your build pipeline or a dependency may have been tampered with. For a vendor or upstream package compromise, also use [supply chain and third party](supply-chain-third-party.md).

The phases loop. The first loop is "revoke and check use". The second loop is "what did they do with it". Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- Secret scanning alert (GitHub, GitLab, your own scanner) or push protection bypass.
- A cloud provider or vendor notice that a key was found exposed.
- Unexpected API use of a key from new IPs, or cloud billing spikes.
- A security researcher or bug bounty report with a leaked token.
- Pipeline changes: new workflow files, modified build scripts, new self-hosted runners, new deploy keys, changed branch protections, unexpected artifacts.
- A build that pulls a dependency, action or image that changed upstream (tag moved, new version with a malicious post-install).
- Secrets printed in CI logs, or pull requests from forks that trigger workflows with secrets access.

## First 60 minutes

1. Identify the secret: type, owner, what it grants, where it was exposed, and for how long. The commit timestamp is your exposure start.
2. Decide: revoke now. Secrets in public view should be assumed harvested, because automated scrapers exist. GitHub's own guidance is to revoke or rotate first, since that stops access, and rewrite history is secondary.
3. Before revoking, snapshot the secret's activity: the vendor's audit trail or access log for that credential. Some platforms lose usage history when you delete the credential.
4. Revoke or rotate. Prefer deactivate over delete where the platform allows.
5. Check use of the secret during the exposure window (see Scope).
6. Find every other place the secret lives: other repos, forks, wikis, container image layers, CI variables, chat, tickets, screenshots.
7. If the leak was in a pipeline, freeze deployments from it until you have reviewed workflow files and runner state.
8. Pull CI run logs and artifacts for the window before they expire.
9. Check whether the same person, repo or machine leaked other secrets (an infostealer on a developer laptop looks like this).
10. Record the timeline: committed, pushed, discovered, revoked.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Git history, forks, PR refs | When and where the secret appeared | `git log -S 'SECRET_FRAGMENT' --all`, clone a mirror (`git clone --mirror`) | Force-pushes and deletions hide it from the UI but not from forks or clones. Mirror before rewriting. |
| Secret scanning alert | Secret type, validity status, locations | Repository security tab or API | Alerts persist until closed. |
| GitHub audit log | Org and repo events: key adds, settings, token use | Org settings, API, streaming | Org audit log covers events from the last 180 days. |
| GitHub Actions logs and artifacts | Workflow runs, secrets exposure in output, artifact tampering | Actions tab or API | Default 90 days, and can be shortened by repo settings. |
| Cloud audit logs for the key | What the secret did (CloudTrail, Azure Activity Log, GCP audit) | See the [AWS](aws.md), [Azure](azure.md) and [GCP](gcp.md) playbooks | 90 days (CloudTrail event history and Azure Activity Log), 400 days for GCP admin activity. |
| Vendor API logs (Stripe, Twilio, Slack, etc.) | Calls made with the key | Vendor dashboard or API | Vendor specific. Ask for logs early. |
| Runner and build host | Malware, modified tooling, persistence | Image the host. Self-hosted runners may be long-lived. | Ephemeral runners are gone after the job. |
| Lockfiles and build provenance | Which dependency or action versions were used | Repo history, SBOM, build attestations | Only if kept. |

## Scope

- Was the secret ever used by someone who should not have? Compare IPs, user agents and timing in the platform's logs against known infrastructure.
- What could it do? A read-only analytics token is a different incident from a cloud admin key.
- If used: what did the attacker create, read, or change, and what did they use to persist?
- If the secret reached CI: could a workflow exfiltrate other secrets? Check whether untrusted code (fork PRs, third-party actions) ran with access.
- Supply chain: which builds and releases were produced while the pipeline was compromised? Which artifacts shipped to customers?

```bash
# Where does a leaked value (or its fingerprint) appear in history?
git log --all -S'AKIAEXAMPLEKEYID' --oneline

# Recently changed workflow files
git log --since="30 days ago" --name-status -- .github/workflows/

# Mirror for evidence, before any rewrite
git clone --mirror https://github.com/ORG/REPO.git
```

## Contain

- Revoke or rotate the exposed secret at the issuer. Updating the repo does nothing until the credential itself is dead. For cloud keys, deactivate (`aws iam update-access-key --status Inactive`) or disable (`gcloud iam service-accounts keys disable`) so evidence remains.
- Mark GitHub secret scanning alerts as revoked only after you actually revoked.
- Disable workflows or runners that are suspect. Remove self-hosted runners from the pool and keep their disks.
- Require review for workflow file changes, and restrict `pull_request_target` and fork workflows.
- Pause releases and deployments from the affected pipeline.

> **Warning:** Deleting the key or token before capturing its usage may erase the only record of what the attacker did. Pull logs first, unless the exposure is live and the key is highly privileged. In that case revoke now.

> **Warning:** Rewriting git history (force-push) does not protect you. Forks, clones, caches and scrapers keep the old commits. It also destroys your own evidence. Revoke first, mirror, then decide whether the rewrite is worth the disruption.

> **Warning:** Re-running or deleting CI runs can overwrite logs and artifacts you need.

## Eradicate

- Remove the secret from code and replace it with a secret store reference (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, Vault, or the CI platform's encrypted secrets).
- If you choose to rewrite history, use a purpose-built tool such as [git filter-repo](https://github.com/newren/git-filter-repo), coordinate with every contributor, and ask the hosting provider to purge cached views. Follow [GitHub's guidance on removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
- Remove attacker footholds from the pipeline: workflow files, deploy keys, webhooks, runner registrations, unauthorized OAuth apps, branch protection changes.
- Rotate every secret the pipeline could read, since a compromised workflow can print them all. If the key reached a cloud account, use [AWS](aws.md), [Azure](azure.md) or [GCP](gcp.md); for clusters, [Kubernetes and containers](kubernetes-containers.md).
- Pin third-party actions and dependencies to full commit SHAs or digests.
- Rebuild and re-sign any artifacts produced during the compromise window, and decide whether customers need a notice.

## Recover

- Move to short-lived credentials: OIDC federation from CI to cloud, workload identity, and tokens that expire.
- Turn on push protection and secret scanning, pre-commit hooks, and scan container images and logs.
- Validate: the old secret is dead (try it, safely), no use after the revocation time, pipeline files match reviewed versions, artifacts rebuilt from clean source, and no new unknown runners or deploy keys.
- Monitor: alerts on workflow file changes, new deploy keys, new tokens, anomalous use of CI service accounts, and secret scanning hits across repos.

## Notify

- Internal: the secret owner, repo owner, security, platform team, legal.
- The issuer or vendor when they can revoke or provide logs.
- Customers if shipped software was affected, and if their data was reachable through the credential (see [data breach](data-breach-exfiltration.md)). Confirm deadlines with counsel. For public companies, counsel will also weigh disclosure rules for material incidents (the SEC's cybersecurity rule sets a four business day Form 8-K deadline after a materiality determination).
- Law enforcement through counsel when theft is confirmed.

## Common mistakes

- Rewriting history and calling it fixed while the key still works.
- Revoking one key and missing copies in forks, images, logs and wikis.
- Not checking usage. "Nobody used it" must be shown, not assumed.
- Rotating the key in prod but not in the CI variables, then reverting during an outage.
- Trusting mutable tags (`@v3`, `latest`) for actions and images.
- Forgetting that a CI compromise exposes every secret in scope, not just the one you saw.

## References

- GitHub, [Remediating a leaked secret](https://docs.github.com/en/code-security/secret-scanning/working-with-secret-scanning-and-push-protection/remediating-a-leaked-secret)
- GitHub, [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- GitHub, [Reviewing the audit log for your organization](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization)
- GitHub, [Removing workflow artifacts](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/removing-workflow-artifacts) (90 day default retention)
- [git filter-repo](https://github.com/newren/git-filter-repo)
- MITRE ATT&CK, [T1552.001 Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- SEC, [Final rule on cybersecurity disclosure](https://www.sec.gov/files/rules/final/2023/33-11216.pdf)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
