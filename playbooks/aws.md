# AWS

> Use this when AWS credentials, an IAM identity, an EC2 instance, or data in an AWS account is compromised or abused ([crypto mining](cryptojacking.md), data theft, ransomware on S3, rogue IAM). For a hijacked SSO user, also use [account takeover](account-takeover.md). For EKS, add [Kubernetes and containers](kubernetes-containers.md).

The phases loop. Scope, contain, eradicate, and go back to scope whenever CloudTrail shows a new principal or region. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0), including its cloud chapter.

## Signs you have this

- GuardDuty findings such as `UnauthorizedAccess:IAMUser/...` (credential use from odd places, or instance credentials used outside the instance).
- Activity in regions you never use, especially large GPU instance launches.
- New IAM users, access keys, roles, or policy attachments you did not make. `CreateAccessKey`, `AttachUserPolicy`, `CreateLoginProfile` and `UpdateAssumeRolePolicy` events from an unfamiliar principal.
- CloudTrail `StopLogging`, `DeleteTrail`, or changes to the S3 bucket holding logs.
- Public S3 buckets, snapshots shared to unknown accounts, or large `GetObject` volume.
- An AWS Health or abuse notice that your access key was exposed.
- Root user sign-in. Treat any as an incident until proven otherwise.

## First 60 minutes

1. Do not delete anything. Open a ticket and get the AWS account ID and list of affected principals.
2. Identify the entry point: access key (`AKIA...` long-term, `ASIA...` temporary), console login, EC2 role, or federated SSO.
3. Confirm who you are before you act: `aws sts get-caller-identity`. Use a dedicated, pre-provisioned IR role, not the compromised principal.
4. Make sure CloudTrail is still logging. If not, restore it (see Contain), and note the gap.
5. Copy CloudTrail logs and any relevant S3 server access or VPC Flow Logs to an evidence account or bucket with object lock.
6. Look up everything the compromised key or role did (see Scope).
7. Contain the identity (deny policy, key deactivation, session revocation).
8. Snapshot suspect EC2 volumes before you stop or terminate anything.
9. Check all regions and all accounts in the organization, not just the one that alerted.
10. Review the root account: MFA, access keys (there should be none), recent sign-ins.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| CloudTrail event history | Management events by user, key, event name | Console or `aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=<name>` | 90 days of management events per region. |
| CloudTrail trail (S3 or CloudTrail Lake) | Longer history, and data events if enabled | Query with Athena or Lake | Only as long as you kept it. Data events (S3 object, Lambda) are off unless you enabled them. |
| GuardDuty findings | Detected anomalies, with resource and actor | Console, `aws guardduty list-findings --detector-id <id>` | Findings age out. Export them. |
| IAM credential report and access key use | Key age, last used service and region | `aws iam generate-credential-report`, `aws iam get-access-key-last-used --access-key-id <id>`, `aws iam list-access-keys --user-name <name>` | Point in time. |
| VPC Flow Logs, ALB, S3 access logs, DNS query logs | Network flows and data access | Your configured destination | Only if enabled beforehand. |
| EC2 disks and memory | Malware, attacker tools | `aws ec2 create-snapshot --volume-id vol-0123 --description "IR case 123"`, plus memory via your agent | Memory is lost on stop or terminate. |
| IAM state | Users, roles, policies, trust policies | `aws iam` list and get calls, or AWS Config history | Config only if enabled. |

## Scope

- Which principal was used, from which IPs and user agents? Search by access key ID, not just user name.
- What was the first malicious event? Work backward until activity looks normal.
- What did it do: `AssumeRole` chains, `CreateUser`, `CreateAccessKey`, `RunInstances`, `PutBucketPolicy`, `ModifySnapshotAttribute`, `DeleteTrail`?
- Which other principals did it create or assume into, including cross-account roles?
- What data was read? Only data events can tell you. If they were off, say so in the report.
- Other regions? Run lookups in each region you can enumerate.

```bash
# Everything one access key did (repeat per region)
aws cloudtrail lookup-events --region us-east-1 \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIAEXAMPLEKEYID \
  --max-results 50

# Specific high-risk events
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateAccessKey
```

Verify the attribute names with `aws cloudtrail lookup-events help`. For serious volume, query the trail in Athena or CloudTrail Lake rather than paging the API.

## Contain

Preserve evidence first. Then:

- **IAM user key:** deactivate rather than delete: `aws iam update-access-key --user-name <name> --access-key-id <id> --status Inactive`. Inactive keys can be reactivated if you broke production, and the key metadata stays.
- **Attach a deny-all policy** to the user or role, for example with `aws iam put-user-policy` for users. AWS applies the managed `AWSCompromisedKeyQuarantineV3` policy itself when it finds an exposed key. Do not remove it, and follow the support case AWS opens.
- **Role sessions:** temporary credentials stay valid until they expire (up to 12 hours for role sessions, and up to 36 hours for IAM user session tokens). Updating the role's policy affects existing sessions. In the console, "Revoke active sessions" attaches an `AWSRevokeOlderSessions` inline policy that denies sessions issued before now. In the CLI or SDK, use a deny policy with an `aws:TokenIssueTime` condition.
- **Console users:** delete the login profile or reset the password, and require MFA.
- **EC2:** swap the security group for an isolation group with no ingress or egress: `aws ec2 modify-instance-attribute --instance-id i-0123 --groups sg-isolate`. This keeps the instance running with memory intact. Connections already tracked by the old security group can survive the change, so add a network ACL deny if you need an immediate cut. Remove or replace its instance profile only after you capture the role's activity.
- **S3:** block public access, and preserve versions and logs.
- **Logging:** if the attacker stopped a trail, turn it back on and note the gap.

> **Warning:** Stopping or terminating an instance destroys memory and, for instance-store volumes, disk. Snapshot and capture first.

> **Warning:** Deleting the IAM user, role or key destroys evidence and breaks lookups. Deactivate and deny. Delete later.

> **Warning:** Deleting what the attacker created (instances, users) before you capture it removes your scoping trail. Quarantine it with tags and deny policies instead.

## Eradicate

- Remove attacker-created users, roles, keys, OIDC providers, SAML providers, Lambda functions, EC2 instances, access points, and cross-account trust policy entries after exporting their config.
- Rotate every secret the compromised identity could read, including Secrets Manager, SSM Parameter Store, database passwords and CI/CD tokens.
- Fix the root cause: leaked key in code ([leaked secrets playbook](leaked-secrets-and-cicd.md)), over-broad role, SSRF to the instance metadata service (move to IMDSv2), or a phished SSO user.
- Look again for persistence in every region, including EventBridge rules, Lambda triggers, and backdoor roles.

## Recover

- Replace long-term keys with roles or IAM Identity Center where possible.
- Validate: no activity from attacker IPs or key IDs, no unknown principals, CloudTrail covering all regions, GuardDuty enabled, and the billing graph back to baseline.
- Monitor: alerts on root use, `CreateAccessKey`, `StopLogging`, policy attachments of admin access, and activity in unused regions. Keep tighter alerts for 30 days.
- Consider an SCP to deny unused regions and block disabling CloudTrail.

## Notify

- Internal: security, cloud platform owners, finance (billing impact), legal.
- AWS Support and the AWS abuse team if you received an abuse notice. Check your agreement for reporting expectations.
- Customers and regulators depend on what data was reachable. If you lack data events, that uncertainty is itself a finding. See the [data breach playbook](data-breach-exfiltration.md) and confirm deadlines with counsel.

## Common mistakes

- Deleting the key instead of deactivating it.
- Looking only in the console's default region.
- Fixing the access key and leaving a role the attacker created.
- Forgetting temporary credentials outlive a key deactivation.
- No data-event logging, so you cannot say what was read.
- Stopping the instance and losing memory.

## References

- AWS, [Viewing CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- AWS, [Revoking IAM role temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)
- AWS, [Disabling permissions for temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html)
- AWS re:Post, [Potential account compromise](https://repost.aws/knowledge-center/potential-account-compromise)
- AWS CLI: [update-access-key](https://docs.aws.amazon.com/cli/latest/reference/iam/update-access-key.html), [create-snapshot](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-snapshot.html), [modify-instance-attribute](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-instance-attribute.html), [get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)
- AWS, [GuardDuty finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
