# CKA (Certified Kubernetes Administrator) Exam Preparation Checklist

> A comprehensive preparation checklist for the Certified Kubernetes Administrator (CKA) exam.

---

## 📋 Exam Overview

| Detail | Information |
|--------|-------------|
| **Exam Duration** | 2 hours |
| **Format** | Performance-based (hands-on tasks) |
| **Passing Score** | 66% |
| **Environment** | Remote proctored, browser-based terminal |
| **Allowed Resources** | kubernetes.io/docs, kubernetes.io/blog, helm.sh/docs |
| **Validity** | 3 years |

---

## 📋 Exam Domain Weights

| Domain | Weight |
|--------|--------|
| Cluster Architecture, Installation & Configuration | 25% |
| Workloads & Scheduling | 15% |
| Services & Networking | 20% |
| Storage | 10% |
| Troubleshooting | 30% |

---

## ✅ Domain 1: Cluster Architecture, Installation & Configuration (25%)

### Cluster Installation
- [ ] Install a Kubernetes cluster using `kubeadm`
- [ ] Configure a highly available control plane
- [ ] Join worker nodes to a cluster
- [ ] Configure `kubeadm` with a custom `ClusterConfiguration`
- [ ] Understand `kubeadm init` flags: `--pod-network-cidr`, `--service-cidr`, `--apiserver-advertise-address`

### Cluster Upgrades
- [ ] Upgrade a cluster from one minor version to the next using `kubeadm`
- [ ] Upgrade control plane nodes one at a time
- [ ] Upgrade worker nodes with drain and uncordon
- [ ] Verify cluster health after upgrade

### etcd Backup & Restore
- [ ] Create an etcd snapshot using `etcdctl snapshot save`
- [ ] Verify snapshot integrity using `etcdctl snapshot status`
- [ ] Restore etcd from a snapshot
- [ ] Configure etcd backup automation

### RBAC
- [ ] Create Roles and ClusterRoles
- [ ] Create RoleBindings and ClusterRoleBindings
- [ ] Verify permissions using `kubectl auth can-i`
- [ ] Create ServiceAccounts with specific permissions
- [ ] Understand the difference between namespace-scoped and cluster-scoped resources

### Cluster Configuration
- [ ] Configure `kubectl` with multiple cluster contexts
- [ ] Switch between contexts using `kubectl config use-context`
- [ ] Configure kubeconfig file manually
- [ ] Understand API server flags and their security implications

---

## ✅ Domain 2: Workloads & Scheduling (15%)

### Deployments & ReplicaSets
- [ ] Create and manage Deployments
- [ ] Perform rolling updates and rollbacks
- [ ] Configure `maxSurge` and `maxUnavailable`
- [ ] Scale Deployments imperatively and declaratively
- [ ] Use `kubectl rollout` commands

### StatefulSets & DaemonSets
- [ ] Create StatefulSets with `volumeClaimTemplates`
- [ ] Understand ordered pod creation and deletion
- [ ] Create DaemonSets and understand their scheduling behavior

### Jobs & CronJobs
- [ ] Create Jobs with specific completion and parallelism settings
- [ ] Create CronJobs with appropriate schedule expressions
- [ ] Configure `concurrencyPolicy` and `failedJobsHistoryLimit`

### Scheduling
- [ ] Configure node selectors and node affinity
- [ ] Configure taints and tolerations
- [ ] Configure pod affinity and anti-affinity
- [ ] Configure topology spread constraints
- [ ] Create and use PriorityClasses

### Autoscaling
- [ ] Configure Horizontal Pod Autoscaler (HPA)
- [ ] Understand VPA concepts

---

## ✅ Domain 3: Services & Networking (20%)

### Services
- [ ] Create ClusterIP, NodePort, and LoadBalancer services
- [ ] Understand service selectors and endpoints
- [ ] Configure headless services
- [ ] Understand `externalTrafficPolicy`

### Ingress
- [ ] Create Ingress resources with path-based and host-based routing
- [ ] Configure TLS for Ingress
- [ ] Understand Ingress controller deployment

### NetworkPolicy
- [ ] Create NetworkPolicies to restrict pod communication
- [ ] Implement default-deny policies
- [ ] Configure ingress and egress rules
- [ ] Understand `podSelector` and `namespaceSelector`

### DNS
- [ ] Understand CoreDNS configuration
- [ ] Troubleshoot DNS resolution issues
- [ ] Understand DNS naming conventions for services and pods

---

## ✅ Domain 4: Storage (10%)

### PersistentVolumes
- [ ] Create PersistentVolumes manually
- [ ] Create PersistentVolumeClaims
- [ ] Understand access modes and reclaim policies
- [ ] Configure StorageClasses for dynamic provisioning
- [ ] Mount PVCs in pods

### Volume Types
- [ ] Use `emptyDir`, `hostPath`, `configMap`, and `secret` volumes
- [ ] Understand when to use each volume type
- [ ] Configure volume mounts with `subPath`

---

## ✅ Domain 5: Troubleshooting (30%)

### Pod Troubleshooting
- [ ] Diagnose and fix `CrashLoopBackOff` pods
- [ ] Diagnose and fix `Pending` pods
- [ ] Diagnose and fix `OOMKilled` containers
- [ ] Use `kubectl describe`, `kubectl logs`, `kubectl exec`

### Node Troubleshooting
- [ ] Diagnose `NotReady` nodes
- [ ] Fix kubelet failures
- [ ] Understand node conditions and their meanings

### Cluster Component Troubleshooting
- [ ] Diagnose API server issues
- [ ] Diagnose etcd issues
- [ ] Diagnose scheduler and controller manager issues
- [ ] Fix broken static pod manifests

### Networking Troubleshooting
- [ ] Diagnose service connectivity issues
- [ ] Diagnose DNS resolution failures
- [ ] Verify endpoint configuration

---

## ✅ Essential kubectl Commands to Master

```bash
# Resource management
kubectl apply -f <file>
kubectl create <resource> --dry-run=client -o yaml
kubectl get <resource> -o yaml
kubectl describe <resource>
kubectl delete <resource>
kubectl edit <resource>
kubectl patch <resource>

# Debugging
kubectl logs <pod> --previous
kubectl exec -it <pod> -- /bin/sh
kubectl debug -it <pod> --image=busybox
kubectl port-forward <pod> <local>:<remote>
kubectl cp <pod>:<path> <local-path>

# Cluster management
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl cordon <node>
kubectl uncordon <node>
kubectl taint nodes <node> key=value:NoSchedule

# Rollouts
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout restart deployment/<name>

# Context management
kubectl config get-contexts
kubectl config use-context <context>
kubectl config set-context --current --namespace=<namespace>

# Output formats
kubectl get pods -o wide
kubectl get pods -o yaml
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods --sort-by='.metadata.creationTimestamp'
```

---

## ✅ Exam Tips

- [ ] Set up shell aliases at the start: `alias k=kubectl`, `export do="--dry-run=client -o yaml"`
- [ ] Enable kubectl autocomplete: `source <(kubectl completion bash)`
- [ ] Use `kubectl explain` to look up resource fields
- [ ] Use `--dry-run=client -o yaml` to generate YAML templates
- [ ] Read each question carefully and note the context/namespace
- [ ] Switch contexts at the start of each question
- [ ] Manage time: skip hard questions and return to them
- [ ] Use the Kubernetes documentation efficiently
- [ ] Practice with `killer.sh` exam simulator
- [ ] Time yourself on common tasks (etcd backup, cluster upgrade)
