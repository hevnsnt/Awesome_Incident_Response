# Kubernetes and Containers

> Use this when a pod, container, node, or cluster credential is compromised: cryptominers, a shell in a pod, a stolen kubeconfig or service account token, a malicious image, or an exposed API server or dashboard.

The phases loop. Scope the blast radius (pod, node, namespace, cluster, cloud account), contain, eradicate, repeat. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- Runtime alerts (Falco, EDR, cloud provider threat detection): shell spawned in a container, outbound connection to a mining pool, write to a sensitive host path.
- High CPU on pods with no matching workload change.
- Pods or Deployments you did not create, privileged pods, `hostPath` mounts, `hostNetwork`, or DaemonSets in `kube-system` that nobody owns.
- New `ClusterRoleBinding` to `cluster-admin`, or a service account with new broad permissions.
- API server audit log showing `exec`, `create pods`, or `get secrets` from an unfamiliar user or service account.
- Cloud-side: the node's or pod's cloud credentials used from outside the cluster (metadata server or workload identity abuse). Use the [AWS](aws.md), [Azure](azure.md) or [GCP](gcp.md) playbook for that side.
- Images from unexpected registries or with changed digests.

## First 60 minutes

1. Establish scope tier: single container, a node, a namespace, or cluster-admin. This decides everything.
2. Work from your own IR kubeconfig. Check what you can do with `kubectl auth can-i --list`.
3. Capture cluster state before changing it: pods, deployments, daemonsets, RBAC, secrets metadata, events.
4. Capture the suspect pod: manifest, logs, image digest, node it runs on, service account.
5. Make sure API server audit logs and container logs are exported off the cluster.
6. Identify the service account the pod used and its RBAC. Check whether it can read secrets or create pods.
7. Check the node: other pods on it, host processes, mounted sockets (container runtime socket, `/var/run`), credentials on the node.
8. Isolate the pod (see Contain) rather than deleting it.
9. Check whether the same image or Deployment spec exists elsewhere.
10. Check cloud credentials reachable from the pod and node, and treat them as exposed if the pod was compromised.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Kubernetes API audit log | Who did what through the API (exec, create, get secrets) | Cluster audit sink, or managed service logs (EKS, AKS, GKE audit logging) | Only if audit policy and export were enabled. Managed services have separate toggles and retention. |
| Pod manifest and spec | Image, args, service account, volumes, security context | `kubectl get pod NAME -n NS -o yaml > pod.yaml` | Gone when the pod is deleted. |
| Container logs | App and attacker output | `kubectl logs NAME -n NS --all-containers` | Lost when the pod is deleted unless shipped. |
| Cluster events | Scheduling, image pulls, restarts | `kubectl get events -A --sort-by=.lastTimestamp` | Events expire quickly. Capture now. |
| RBAC | Roles, bindings, and who can do what | `kubectl get clusterrolebindings,rolebindings -A -o yaml` | Current state only. |
| Container filesystem and processes | Dropped tools, persistence | Debug container: `kubectl debug -it POD --image=busybox:1.28 --target=CONTAINER`, or `kubectl debug POD -it --image=ubuntu --share-processes --copy-to=POD-debug` | Ephemeral containers are not removable once added. Pod copy preserves the original untouched. |
| Node | Host compromise, runtime state | EDR, disk snapshot via cloud API, forensic collection from the host | Gone if the node is replaced by autoscaling. |
| Image and registry | Malicious layers, push history | Pull by digest, registry audit logs, image scan | Tags move. Record the digest. |
| Network flows | C2, lateral movement | CNI flow logs, cloud VPC flow logs | Only if enabled. |

## Scope

- What did the attacker's service account or user do through the API? Search audit for `exec`, `pods/exec`, `secrets` reads and `create` on workloads.
- Did they break out to the node? Look for privileged pods, `hostPath`, a mounted runtime socket, and host-level processes.
- Did they read Secrets? Assume every secret that the service account could read is exposed, including those in other namespaces.
- Did they reach cloud credentials (node role, workload identity, mounted keys)?
- What did they deploy: miners, backdoor Deployments, CronJobs, DaemonSets, admission webhooks?
- Which images are involved, and who built and pushed them?

```bash
# What can this service account do?
kubectl auth can-i --list --as=system:serviceaccount:NAMESPACE:SA_NAME -n NAMESPACE

# Find privileged or host-mounting pods
kubectl get pods -A -o json | jq -r '.items[] | select(.spec.hostNetwork==true or (.spec.volumes[]?.hostPath)) | "\(.metadata.namespace)/\(.metadata.name)"'

# Workloads created recently
kubectl get deploy,ds,cronjob,job -A --sort-by=.metadata.creationTimestamp
```

## Contain

Capture state and logs first, then:

- **Isolate the pod without killing it.** Relabel it so it falls out of its Service and ReplicaSet selector (`kubectl label pod NAME app- quarantine=true`, adjusting for your labels). Apply a NetworkPolicy that denies ingress and egress to pods labeled `quarantine=true`. NetworkPolicy only works if your CNI enforces it. Test that assumption.
- **Isolate the node:** `kubectl cordon NODE` marks it unschedulable and stops new pods landing, without touching running ones. Combine with a cloud security group change for network isolation.
- **Credentials:** delete or rotate the service account token or kubeconfig the attacker used, remove malicious RoleBindings, and rotate cloud keys reachable from the pod. Service account tokens issued through TokenRequest are time-limited and bound to objects, but long-lived secret-based tokens stay valid until you delete the Secret.
- **Registry:** block the bad image digest and pause pipelines that can deploy it.

> **Warning:** `kubectl delete pod` and node termination wipe container filesystems, memory and logs, and a controller will recreate a clean-looking replacement. Capture first.

> **Warning:** `kubectl debug` with an ephemeral container modifies the pod, and ephemeral containers cannot be removed. Prefer `--copy-to` to debug a copy and leave the original intact.

> **Warning:** Draining the node reschedules workloads and destroys what you wanted to examine. Cordon, do not drain, until you have an image.

## Eradicate

- Remove attacker workloads, CronJobs, DaemonSets, admission webhooks, RBAC bindings, and unknown ServiceAccounts after export.
- Rebuild affected nodes from a known-good image. Do not clean a node the attacker may have escaped to. For a self-managed node you must triage in place, use the [Linux server compromise playbook](linux-server-compromise.md).
- Rebuild images from source and sign them. Never repair a compromised image in place.
- Rotate every secret the compromised identity could read, plus cloud credentials, registry credentials and CI tokens.
- Fix the root cause: exposed API server or dashboard, vulnerable app (RCE), over-permissive RBAC, privileged pod, or a poisoned image ([leaked secrets and CI/CD](leaked-secrets-and-cicd.md), [supply chain and third party](supply-chain-third-party.md)).
- Re-scope. Check other clusters and namespaces that share images, credentials or CI.

## Recover

- Redeploy from source control with admission controls: Pod Security Standards, image signature or digest policy, no `latest` tags.
- Validate: no workloads outside known manifests, RBAC matches the reviewed baseline, no unexpected egress, runtime detection quiet for 14 days, cloud credentials rotated.
- Monitor: audit alerts on `pods/exec`, secret reads, new ClusterRoleBindings, privileged pod creation, and DaemonSet changes in system namespaces.
- Turn on audit logging and ship it off-cluster, plus container stdout, if you were missing them.

## Notify

- Internal: security, platform team, application owners, cloud account owner, legal.
- Cloud provider support if the cluster is managed and a node or control plane issue is suspected.
- Customers and regulators depend on what the secrets and workloads touched. Confirm deadlines with counsel.

## Common mistakes

- Deleting the pod, and losing the one artifact that mattered.
- Fixing the container but not the service account, the node or the cloud role behind it.
- Assuming NetworkPolicy works without checking the CNI.
- Missing the CronJob or DaemonSet that brings the miner back (see [cryptojacking](cryptojacking.md)).
- No audit logs, so nobody can say what was read.
- Treating "the image was scanned" as proof of safety.

## References

- Kubernetes, [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- Kubernetes, [Debug running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) (ephemeral containers, `--copy-to`)
- Kubernetes, [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- Kubernetes, [kubectl cordon](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_cordon/), [kubectl label](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_label/), [kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/)
- Kubernetes, [Service account administration](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- MITRE ATT&CK, [T1610 Deploy Container](https://attack.mitre.org/techniques/T1610/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
