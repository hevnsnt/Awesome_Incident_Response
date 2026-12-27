# Azure

> Use this when an Azure subscription, a managed identity or service principal, a VM, a storage account, or a Key Vault is compromised or abused. For the user identity side of Entra ID, pair this with the [account takeover](account-takeover.md) and [Entra compromise](active-directory-entra-compromise.md) playbooks. For AKS, add [Kubernetes and containers](kubernetes-containers.md). For mining, see [cryptojacking](cryptojacking.md).

The phases loop. Scope, contain, eradicate, and return to scope when the Activity Log shows a new role assignment or identity. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0), including its cloud chapter.

## Signs you have this

- Defender for Cloud alerts: suspicious resource creation, anomalous access to storage or Key Vault, VM compromise indicators.
- New role assignments at subscription or management group scope, especially Owner or User Access Administrator.
- Resources in regions or resource groups you do not use, especially large VM sizes (mining).
- New credentials on a service principal or app registration, or a managed identity used from outside Azure.
- Storage account key or SAS token use from unfamiliar IPs, or public blob access suddenly enabled.
- Diagnostic settings deleted, or Activity Log export disabled.
- Run Command, custom script extensions, or Automation runbooks executed on VMs by an unexpected principal.

## First 60 minutes

1. Open a ticket. Record tenant ID and subscription IDs involved.
2. Work from a dedicated IR identity with read access and a break-glass path to write. Do not use the compromised identity.
3. Export the Activity Log for the subscription right now (90 day retention, see Evidence).
4. Identify the initial identity: user, service principal, managed identity, or a leaked key or SAS.
5. List role assignments for that identity and everything it created or touched.
6. Snapshot suspect VM disks before you stop or delete anything.
7. Check for changes to logging: diagnostic settings, Log Analytics workspace, Defender plans.
8. Review Key Vault and storage access logs if they were enabled.
9. Check other subscriptions the same identity can reach. Management group roles cascade.
10. Decide containment order. If data theft is likely, speed matters more than stealth.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Azure Activity Log | Control-plane operations: role assignments, resource create/delete, VM run commands | Portal, `az monitor activity-log list --caller <upn or app id> --offset 30d`, or export | 90 days, then deleted unless sent to a diagnostic setting. |
| Entra sign-in and audit logs | Who authenticated, app consent, credential adds | Portal, Graph, Log Analytics | 7 days Free, 30 days P1/P2. |
| Resource logs (Key Vault, Storage, NSG flow logs, SQL) | Data-plane access: secret reads, blob downloads | Diagnostic settings to Log Analytics or storage | Only exists if enabled beforehand. |
| Microsoft Defender for Cloud alerts | Detections and recommended actions | Portal or export | Check plan and workspace retention. |
| VM disks | Malware, attacker tools, persistence | `az snapshot create --resource-group <rg> --name ir-case123-osdisk --source <managed-disk-resource-id>` | Disk is current state. Memory is lost on stop or deallocate. |
| Role assignments | Persistence in RBAC | `az role assignment list --all --assignee <object-id>` | Current state only. Changes are in the Activity Log. |
| Service principal credentials | Added secrets or certs | `az ad sp credential list --id <app-id>` | Current state. Dates of creation are in the output. |

## Scope

- Which identity did the attacker use, and how did they get it?
- What did it do on the control plane? Filter the Activity Log by caller and by operation names such as role assignment writes, VM run commands, key listing and policy changes.
- Which data-plane resources did it reach: storage keys listed, secrets read, databases queried?
- Which other identities, role assignments, service principals, runbooks, Logic Apps or automation accounts did it create or modify?
- Did the attacker pivot into Entra (consent grants, new app registrations, see [SaaS and OAuth abuse](saas-oauth-abuse.md)) or into on-prem via hybrid connectors?

```bash
# Control-plane actions by one caller, last 30 days
az monitor activity-log list --caller attacker@contoso.com --offset 30d \
  --query "[].{time:eventTimestamp, op:operationName.value, status:status.value, rg:resourceGroupName}" -o table

# All role assignments in the subscription
az role assignment list --all -o table
```

Run these per subscription. Use Log Analytics (`AzureActivity`, `SigninLogs`) for longer ranges if you export to a workspace.

## Contain

Capture evidence first, then:

- **User:** revoke sessions (`Revoke-MgUserSignInSession -UserId user@contoso.com`), reset credentials, remove MFA methods you did not see the user add.
- **Service principal or app:** disable the service principal (in the Entra portal, set "Enabled for users to sign in" to No) and remove the added credentials with `az ad sp credential delete`. Capture the credential list first.
- **Role assignments:** remove attacker-created assignments after exporting them. If you cannot disable the identity yet, reduce its roles to the minimum.
- **VMs:** restrict network access with a network security group rule that blocks inbound and outbound for the instance, rather than shutting it down. Snapshot the disk.
- **Storage and Key Vault:** rotate access keys. That revokes any SAS token signed with the old key (user delegation SAS tokens are revoked by revoking the user delegation keys). Restrict network access to private endpoints or trusted IPs.
- **Logging:** re-enable diagnostic settings if the attacker disabled them. Note the gap.

> **Warning:** Stopping or deallocating a VM destroys volatile memory. Capture memory with your EDR or agent first if the case warrants it.

> **Warning:** Deleting a resource group or the attacker's resources removes the evidence of what they built. Tag and isolate. Delete in Eradicate, after export.

> **Warning:** Rotating a storage key that production uses causes an outage. Plan the cutover, but do not leave a leaked key live.

## Eradicate

- Remove malicious resources, role assignments, service principals, app registrations, automation accounts, runbooks, Logic Apps and extensions.
- Rotate every secret in Key Vaults the identity could read, plus connection strings, storage keys, SQL logins and certificates.
- Fix the entry point: leaked credential ([leaked secrets playbook](leaked-secrets-and-cicd.md)), over-privileged service principal, phished user, exposed management port.
- Search every subscription for the same attacker IPs, user agents and resource naming patterns.

## Recover

- Redeploy from known-good templates (Bicep, Terraform) rather than repairing a compromised VM.
- Prefer managed identities and workload identity federation over secrets. Turn on Privileged Identity Management for subscription roles.
- Validate: Activity Log clean for 14 days, no unknown role assignments, credentials on all service principals date after your rotation, Defender for Cloud has no open high alerts, and logging flows to a workspace you control.
- Monitor: alerts on role assignment writes, diagnostic setting deletes, Key Vault secret reads outside baseline, and new credentials on service principals.
- Send the Activity Log to a Log Analytics workspace or storage account in a separate subscription, so the 90 day limit stops mattering.

## Notify

- Internal: security, cloud platform owners, finance (cost spikes), legal.
- Microsoft support if you need help with subscription-level abuse. Check your support plan.
- Customers and regulators depend on the data reachable. Resource logs may be missing, which limits what you can rule out. Confirm deadlines with counsel.

## Common mistakes

- Waiting more than 90 days to discover you needed the Activity Log.
- Treating Azure and Entra as separate incidents. The attacker does not.
- Forgetting management group and inherited role assignments.
- Rotating the secret but leaving the new service principal credential the attacker added.
- No data-plane logging, so no answer to "what did they read?"

## References

- Microsoft, [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log) (90 day retention)
- Microsoft, [Diagnostic settings in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings)
- Azure CLI: [az monitor activity-log](https://learn.microsoft.com/en-us/cli/azure/monitor/activity-log), [az snapshot](https://learn.microsoft.com/en-us/cli/azure/snapshot), [az role assignment](https://learn.microsoft.com/en-us/cli/azure/role/assignment), [az ad sp credential](https://learn.microsoft.com/en-us/cli/azure/ad/sp/credential)
- Microsoft, [Defender for Cloud security alerts](https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-overview)
- Microsoft, [Compromised and malicious applications playbook](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-compromised-malicious-app)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
