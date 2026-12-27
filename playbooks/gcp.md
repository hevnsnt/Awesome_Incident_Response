# GCP

> Use this when a Google Cloud project, service account, Compute Engine VM, or Cloud Storage data is compromised or abused. For Workspace user accounts, see the [account takeover playbook](account-takeover.md).

The phases loop. Scope, contain, eradicate, then scope again when audit logs show a new service account or project. For GKE, add [Kubernetes and containers](kubernetes-containers.md). Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0), including its cloud chapter.

## Signs you have this

- Security Command Center findings for anomalous IAM grants, service account key creation, or [crypto mining](cryptojacking.md).
- Service account keys created (`CreateServiceAccountKey`) outside your normal pipeline, or a key in a public repo.
- New IAM bindings granting Owner or Editor, or `setIamPolicy` calls from an unfamiliar principal.
- Compute instances in regions you do not use, large GPU machine types, or new projects in your organization.
- Logging sinks deleted or excluded, or `_Default` bucket retention shortened.
- Service account used from an IP outside Google Cloud when it should only run inside.
- A VM's service account token used from outside the VM, which suggests theft through SSRF against the metadata server.

## First 60 minutes

1. Ticket, organization ID, project IDs, and the principal in question.
2. Work from a dedicated IR identity. Do not use the compromised account.
3. Export audit logs now. Data Access logs may not exist (see Evidence).
4. Find the first malicious event and the principal behind it (user, service account, or key ID).
5. List service account keys and IAM bindings for the project.
6. Snapshot suspect VM disks before you stop anything.
7. Check the entire organization, folders and sibling projects. IAM inherits downward.
8. Look at Cloud Storage, BigQuery and Secret Manager access for the identity.
9. Confirm logging is intact: sinks, exclusions, bucket retention.
10. Decide containment order. Notify stakeholders that rotation will break pipelines.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Admin Activity audit logs | Config and IAM changes (always on) | `gcloud logging read` or Logs Explorer | `_Required` bucket keeps 400 days and is not configurable. |
| Data Access audit logs | Reads of resource data and metadata | Logs Explorer | Disabled by default for most services (BigQuery is an exception). If you did not enable them, they do not exist. `_Default` bucket keeps 30 days unless changed. |
| System Event and Policy Denied logs | Google-initiated changes and denied requests | Logs Explorer | `_Default` retention applies. |
| VPC Flow Logs, firewall logs, DNS logs | Network activity | Log buckets or sinks | Only if enabled. |
| Security Command Center | Findings and attack paths | Console or API | Depends on tier. |
| Compute disks | Malware, tools | `gcloud compute disks snapshot DISK_NAME --snapshot-names=ir-case123 --zone=ZONE` | Memory is lost when the VM stops. |
| IAM state | Bindings and keys | `gcloud projects get-iam-policy PROJECT_ID`, `gcloud iam service-accounts keys list --iam-account=SA_EMAIL` | Current state. Changes are in Admin Activity logs. |

## Scope

- Which principal, from which IPs, with which user agents?
- Which IAM changes did it make? Search `SetIamPolicy`, `CreateServiceAccountKey`, `CreateServiceAccount`.
- Did it impersonate other service accounts (`GenerateAccessToken`, `SignJwt`)? Impersonation chains hide the original actor, so follow them.
- What resources were created, and in which projects?
- What data could it read, and do Data Access logs exist to prove it?

```bash
# Everything a principal did in Admin Activity logs, last 7 days
gcloud logging read \
  'logName:"cloudaudit.googleapis.com%2Factivity" AND protoPayload.authenticationInfo.principalEmail="sa-name@project.iam.gserviceaccount.com"' \
  --project=PROJECT_ID --freshness=7d --format=json > sa-activity.json

# Service account key creation anywhere in the project
gcloud logging read \
  'protoPayload.methodName="google.iam.admin.v1.CreateServiceAccountKey"' \
  --project=PROJECT_ID --freshness=30d
```

For organization-wide reach, use an aggregated sink to BigQuery or run the query in Logs Explorer at the org level. Confirm the method names in a sample of your own logs.

## Contain

Capture evidence first, then:

- **Service account key:** disable, do not delete: `gcloud iam service-accounts keys disable KEY_ID --iam-account=SA_EMAIL`. You can re-enable if you break something, and the record remains.
- **Service account:** `gcloud iam service-accounts disable SA_EMAIL` blocks it completely. Expect pipeline failures.
- **User or admin:** suspend the user in Cloud Identity or Workspace. Suspending resets sign-in cookies and OAuth tokens.
- **IAM bindings:** remove attacker-added bindings after export. Remove broad inherited grants only if you know the blast radius.
- **VM:** add a network tag that matches a deny-all firewall rule (`gcloud compute instances add-tags`) to isolate it. Give the rule a higher priority (lower number) than any allow rule, and deny egress as well as ingress. If you must swap its service account, use `gcloud compute instances set-service-account`, which may require stopping the VM (confirm in the command reference). Snapshot and capture memory first either way.
- **Org policy:** enable `constraints/iam.disableServiceAccountKeyCreation` to block new service account keys.

> **Warning:** Stopping a VM destroys memory. Changing its service account may require a stop. Capture first.

> **Warning:** Deleting a service account or project removes its audit trail from your normal views and may be unrecoverable. Disable instead.

> **Warning:** Access tokens already issued remain valid until expiry. Disabling a key blocks new tokens, not existing ones.

## Eradicate

- Delete attacker-created service accounts, keys, VMs, projects, buckets, Cloud Functions, Cloud Run services and scheduled jobs after export.
- Rotate secrets in Secret Manager and anything in environment variables or metadata the identity could read.
- Remove leaked keys from repos ([leaked secrets playbook](leaked-secrets-and-cicd.md)).
- Replace key-based auth with workload identity or attached service accounts.
- Repeat Scope across every project in the org.

## Recover

- Redeploy from infrastructure as code.
- Turn on Data Access audit logs for sensitive services (Cloud Storage, BigQuery, Secret Manager, IAM) so next time you can answer what was read.
- Extend retention and route logs to a bucket or sink in a separate, locked project.
- Validate: no activity from attacker IPs, no unknown principals in IAM policies, no user-managed keys on service accounts that do not need them, SCC clear of high findings.
- Monitor: alerts on `SetIamPolicy`, key creation, new projects, sink changes, and activity from non-Google IPs for workload identities.

## Notify

- Internal: security, platform owners, finance, legal.
- Google Cloud support, per your support tier.
- Customers and regulators depend on the data reachable, and gaps in Data Access logs matter here. See the [data breach playbook](data-breach-exfiltration.md) and confirm deadlines with counsel.

## Common mistakes

- Assuming Data Access logs exist. They are off by default for most services.
- Deleting keys or service accounts, which wipes useful context.
- Fixing one project when IAM was granted at folder or organization level.
- Missing impersonation chains.
- Trusting the `_Default` 30 day bucket for a long dwell time investigation.

## References

- Google Cloud, [Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit)
- Google Cloud, [Configure Data Access audit logs](https://cloud.google.com/logging/docs/audit/configure-data-access)
- Google Cloud, [Logging quotas and retention](https://cloud.google.com/logging/quotas)
- gcloud: [logging read](https://cloud.google.com/sdk/gcloud/reference/logging/read), [keys disable](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/disable), [service-accounts disable](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/disable), [disks snapshot](https://cloud.google.com/sdk/gcloud/reference/compute/disks/snapshot), [add-tags](https://cloud.google.com/sdk/gcloud/reference/compute/instances/add-tags), [set-service-account](https://cloud.google.com/sdk/gcloud/reference/compute/instances/set-service-account), [projects get-iam-policy](https://cloud.google.com/sdk/gcloud/reference/projects/get-iam-policy)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
