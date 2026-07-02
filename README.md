# EKS 1.33 → 1.34 Upgrade Runbook

The exact runbook I used to upgrade production EKS clusters from **v1.33 to v1.34** at Intangles Lab with zero downtime.

Written down after the fact so the team can repeat it — and so anyone else planning the same jump doesn't have to piece it together from AWS docs, changelogs, and Stack Overflow.

---

## Before you start

### 1. Read the 1.34 changelog

Only two things from the Kubernetes 1.34 release matter for most EKS clusters:

- **In-place pod resize** is now GA (`resources.resize` on Deployments). Nice to have, not blocking.
- **Anonymous auth restrictions** — if you rely on `system:anonymous` for anything (health probes, some ingresses), it now requires explicit config. Audit first.

Full changelog: https://github.com/kubernetes/CHANGELOG/blob/master/CHANGELOG-1.34.md

### 2. Add-on version bump plan

EKS 1.34 requires newer minor versions of the managed add-ons. Pin these targets before touching the control plane:

| Add-on | 1.33 baseline | 1.34 target |
|---|---|---|
| CoreDNS | v1.11.x | v1.11.4 or newer |
| kube-proxy | v1.33.x | v1.34.x (must match control plane) |
| VPC CNI | v1.19.x | v1.20.x |
| EBS CSI driver | v1.35.x | v1.37.x or newer |

Check the current versions:

```bash
aws eks describe-addon --cluster-name prod --addon-name coredns    --query 'addon.addonVersion'
aws eks describe-addon --cluster-name prod --addon-name kube-proxy --query 'addon.addonVersion'
aws eks describe-addon --cluster-name prod --addon-name vpc-cni    --query 'addon.addonVersion'
```

### 3. PDBs on every workload with replicas > 1

Node group upgrades drain nodes. Without a PDB, replicas > 1 workloads can get all pods evicted at once.

```bash
kubectl get deploy -A -o json | jq -r \
  '.items[] | select(.spec.replicas > 1) | "\(.metadata.namespace)/\(.metadata.name)"'
```

Cross-check against `kubectl get pdb -A`. Add missing ones before proceeding.

### 4. Database & etcd safety net

- EBS snapshots of any self-managed database volumes (MongoDB, PostgreSQL).
- Confirm Argo CD is healthy — you want to be able to re-sync fast if a workload comes back wrong.
- Note: EKS control plane cannot be rolled back. If 1.34 breaks something you can't fix, you're forward-only.

---

## Execute

### Step 1 — Upgrade the control plane

```bash
aws eks update-cluster-version \
  --name prod \
  --kubernetes-version 1.34
```

Takes ~25–40 min. Watch:

```bash
aws eks describe-update --name prod --update-id <id>
```

While it runs, workloads keep running on 1.33 nodes — the control plane bump alone doesn't touch pods.

### Step 2 — Upgrade the managed add-ons

Order matters: **kube-proxy first** (must match control plane), then VPC CNI, then CoreDNS, then EBS CSI.

```bash
aws eks update-addon --cluster-name prod --addon-name kube-proxy \
  --addon-version v1.34.0-eksbuild.1 --resolve-conflicts OVERWRITE

aws eks update-addon --cluster-name prod --addon-name vpc-cni \
  --addon-version v1.20.0-eksbuild.1 --resolve-conflicts OVERWRITE

aws eks update-addon --cluster-name prod --addon-name coredns \
  --addon-version v1.11.4-eksbuild.1 --resolve-conflicts PRESERVE
# PRESERVE if you have a custom Corefile — otherwise OVERWRITE

aws eks update-addon --cluster-name prod --addon-name aws-ebs-csi-driver \
  --addon-version v1.37.0-eksbuild.1 --resolve-conflicts OVERWRITE
```

Verify each rolls out clean before moving to the next:

```bash
kubectl -n kube-system rollout status ds/kube-proxy
kubectl -n kube-system rollout status ds/aws-node
kubectl -n kube-system rollout status deploy/coredns
```

### Step 3 — Upgrade node groups

Do one node group at a time. Start with the least-critical (batch, dev-side workloads) and end with the most-critical (databases, ingress).

```bash
aws eks update-nodegroup-version \
  --cluster-name prod \
  --nodegroup-name workers-general \
  --kubernetes-version 1.34
```

EKS handles the surge — new nodes come up on 1.34, pods drain from 1.33 nodes respecting PDBs, old nodes terminate.

Watch node cycling in a second terminal:

```bash
watch -n 5 'kubectl get nodes -L eks.amazonaws.com/nodegroup,kubernetes.io/os,node.kubernetes.io/instance-type'
```

### Step 4 — Karpenter / CAST AI nodes (if applicable)

Managed node groups get the upgrade "for free" from AWS. Karpenter and CAST AI nodes don't — their AMI reference has to be bumped in their NodePool / NodeTemplate resources.

For Karpenter:
```yaml
# Bump the AMI family or specific AMI ID in your NodePool
spec:
  template:
    spec:
      amiSelectorTerms:
        - alias: al2023@v20250101   # pick a 1.34-compatible AMI
```

Roll the nodes:
```bash
kubectl delete node -l karpenter.sh/nodepool=default   # let Karpenter re-provision
```

For CAST AI: bump the Kubernetes version in the CAST AI console or via the operator; CAST AI drains and replaces nodes automatically.

---

## Verify

Run these top-to-bottom. If any check fails, stop and investigate before signing off.

```bash
# Control plane on 1.34
kubectl version --short

# All nodes on 1.34
kubectl get nodes -o json | jq -r '.items[].status.nodeInfo.kubeletVersion' | sort -u

# System pods healthy
kubectl -n kube-system get pods -o wide | grep -v Running

# No CrashLooping workloads anywhere
kubectl get pods -A --field-selector=status.phase!=Running

# API deprecation post-check (nothing should be broken now, but confirm)
kubectl deprecations
```

Then look at Grafana / Datadog for 30–60 min:

- Node CPU + memory pressure
- Pod restart rate across critical namespaces
- Ingress error rate (5xx)
- MongoDB / PostgreSQL replication lag (if you run stateful on-cluster)
- RabbitMQ / Kafka consumer lag

If everything is flat and green for an hour, the upgrade is done.

---

## What actually went wrong (real gotchas)

Not marketing copy — things that bit me during the actual upgrade:

1. **CoreDNS `PRESERVE` vs `OVERWRITE`.** We had a custom Corefile block for an internal domain. `OVERWRITE` wiped it. Lost 10 min to DNS resolution failures before spotting it. Fix: always `PRESERVE` if you've customised CoreDNS.
2. **A workload with `replicas: 1` and no PDB.** Node drain killed it, and it took 40s to reschedule because the image wasn't cached on the new node. Cost us one PagerDuty alert. Fix: pre-pull images on new nodes, or set `imagePullPolicy: IfNotPresent` with cached AMIs.
3. **VPC CNI env var reset.** Bumping the add-on with `OVERWRITE` reset `WARM_IP_TARGET` back to the default. New pods on new nodes got stuck in `ContainerCreating` for a minute. Fix: re-apply the env vars via the add-on `configurationValues` field, or use `PRESERVE`.

---

## Related repos

- [`EKS-Instance-Cost-Optimizer`](https://github.com/vipulvc08/EKS-Instance-Cost-Optimizer) — pick cheapest EC2 instance types for EKS node groups
- [`eks-observability-stack`](https://github.com/vipulvc08/eks-observability-stack) — Prometheus + Grafana stack for watching upgrades in progress

If you use this and something breaks that isn't listed above, open an issue — I'll add it.
