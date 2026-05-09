# Kubernetes Cluster Maintenance Checklist

> A comprehensive checklist for routine and planned Kubernetes cluster maintenance operations.

---

## 🔧 Daily Maintenance Tasks

### Cluster Health Monitoring
- [ ] Check all nodes are in `Ready` state: `kubectl get nodes`
- [ ] Check for pods not in `Running` or `Completed` state: `kubectl get pods -A --field-selector=status.phase!=Running`
- [ ] Review recent cluster events for warnings: `kubectl get events --sort-by='.lastTimestamp' -A | grep Warning`
- [ ] Check resource utilization: `kubectl top nodes && kubectl top pods -A`
- [ ] Verify all critical Deployments have desired replica count
- [ ] Check for PVCs in non-Bound state: `kubectl get pvc -A | grep -v Bound`
- [ ] Review Alertmanager for any firing alerts
- [ ] Verify backup jobs completed successfully

---

## 🔧 Weekly Maintenance Tasks

### Capacity Review
- [ ] Review node CPU and memory utilization trends
- [ ] Check PV usage and forecast storage exhaustion
- [ ] Review namespace ResourceQuota utilization
- [ ] Identify over-provisioned and under-provisioned workloads
- [ ] Check cluster autoscaler activity and scaling events
- [ ] Review pod eviction events for resource pressure indicators

### Security Review
- [ ] Check for container images with new critical CVEs
- [ ] Review new RBAC bindings created in the past week
- [ ] Check for pods running as root or with privileged access
- [ ] Review audit logs for suspicious API access patterns
- [ ] Verify Falco is running and generating alerts

### Housekeeping
- [ ] Clean up completed Jobs and their pods: `kubectl delete jobs --field-selector=status.successful=1 -A`
- [ ] Remove unused ConfigMaps and Secrets
- [ ] Clean up old container images on nodes: `crictl rmi --prune`
- [ ] Review and clean up unused PVs in Released state
- [ ] Archive or delete old Helm release history

---

## 🔧 Monthly Maintenance Tasks

### Certificate Management
- [ ] Check certificate expiry for all cluster certificates: `kubeadm certs check-expiration`
- [ ] Renew certificates if expiring within 60 days: `kubeadm certs renew all`
- [ ] Check TLS certificates for Ingress resources
- [ ] Verify cert-manager is renewing certificates automatically
- [ ] Check service mesh certificates (Istio, Linkerd)

### Kubernetes Version Review
- [ ] Check current Kubernetes version: `kubectl version`
- [ ] Review available patch releases for current minor version
- [ ] Review Kubernetes release notes for deprecations affecting your workloads
- [ ] Plan upgrade timeline for minor version upgrades
- [ ] Test upgrade in non-production environment

### etcd Maintenance
- [ ] Verify etcd backup is running and backups are valid
- [ ] Test etcd restore procedure in a non-production environment
- [ ] Check etcd database size: `etcdctl endpoint status --cluster`
- [ ] Compact and defragment etcd if database size is large: `etcdctl defrag --cluster`
- [ ] Review etcd performance metrics (disk latency, leader changes)

### Security Audit
- [ ] Run CIS Kubernetes Benchmark: `kube-bench`
- [ ] Review and remediate any new benchmark failures
- [ ] Audit ClusterRoleBindings for over-privileged accounts
- [ ] Review service account token usage
- [ ] Scan all running container images for vulnerabilities

---

## 🔧 Node Maintenance Procedure

### Pre-Maintenance
- [ ] Notify application teams of planned maintenance window
- [ ] Verify PodDisruptionBudgets allow the drain operation
- [ ] Check that sufficient capacity exists on other nodes
- [ ] Identify any pods with local storage that cannot be rescheduled

### Draining a Node
```bash
# Cordon the node (prevent new pods from being scheduled)
kubectl cordon <node-name>

# Drain the node (evict all pods)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Verify no non-DaemonSet pods remain
kubectl get pods -A --field-selector=spec.nodeName=<node-name>
```

### During Maintenance
- [ ] Perform OS patching, hardware maintenance, or configuration changes
- [ ] Verify node is healthy after maintenance
- [ ] Check container runtime is running: `systemctl status containerd`
- [ ] Check kubelet is running: `systemctl status kubelet`

### Post-Maintenance
```bash
# Uncordon the node
kubectl uncordon <node-name>

# Verify node is Ready
kubectl get node <node-name>

# Verify pods are being scheduled on the node
kubectl get pods -A --field-selector=spec.nodeName=<node-name>
```

- [ ] Verify node shows `Ready` status
- [ ] Verify pods are being scheduled on the node
- [ ] Monitor node for 15 minutes after uncordoning
- [ ] Verify application health after pod rescheduling

---

## 🔧 Cluster Upgrade Procedure

### Pre-Upgrade Checklist
- [ ] Review Kubernetes release notes and changelog
- [ ] Check API deprecations that affect your workloads: `kubectl deprecations` or Pluto
- [ ] Verify all Helm charts are compatible with the new version
- [ ] Test upgrade in development/staging cluster first
- [ ] Notify all stakeholders of the upgrade window
- [ ] Ensure etcd backup is current and tested
- [ ] Verify cluster autoscaler and cloud provider integrations are compatible
- [ ] Check admission webhooks are compatible with new API versions

### Control Plane Upgrade
```bash
# Check available versions
kubeadm upgrade plan

# Upgrade kubeadm
apt-get update && apt-get install -y kubeadm=<version>

# Apply the upgrade
kubeadm upgrade apply v<version>

# Upgrade kubelet and kubectl on control plane
apt-get install -y kubelet=<version> kubectl=<version>
systemctl daemon-reload && systemctl restart kubelet
```

### Worker Node Upgrade
```bash
# For each worker node:
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# On the worker node:
apt-get update && apt-get install -y kubeadm=<version>
kubeadm upgrade node
apt-get install -y kubelet=<version> kubectl=<version>
systemctl daemon-reload && systemctl restart kubelet

# Back on control plane:
kubectl uncordon <node-name>
```

### Post-Upgrade Verification
- [ ] All nodes show the new Kubernetes version: `kubectl get nodes`
- [ ] All control plane pods are running the new version
- [ ] All system pods (CoreDNS, kube-proxy) are updated
- [ ] Application workloads are healthy
- [ ] No deprecated API warnings in logs
- [ ] Run smoke tests on critical applications

---

## 🔧 etcd Backup & Restore

### Backup Procedure
```bash
# Create etcd snapshot
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot-<timestamp>.db
```

### Restore Procedure
```bash
# Stop API server and etcd
systemctl stop kube-apiserver etcd

# Restore from snapshot
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot-<timestamp>.db \
  --data-dir=/var/lib/etcd-restore

# Update etcd configuration to use restored data directory
# Restart etcd and API server
systemctl start etcd kube-apiserver
```

- [ ] Verify cluster is healthy after restore
- [ ] Verify all expected resources are present
- [ ] Test application functionality after restore
