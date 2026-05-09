# Kubernetes Troubleshooting Checklist

> A systematic checklist for diagnosing and resolving common Kubernetes issues in production environments.

---

## 🔍 Pod Troubleshooting

### Pod Not Starting
- [ ] Run `kubectl describe pod <pod-name> -n <namespace>` — check Events section
- [ ] Check pod phase: `kubectl get pod <pod-name> -o jsonpath='{.status.phase}'`
- [ ] Check container status: `kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses}'`
- [ ] Verify image exists and is pullable: check `ErrImagePull` or `ImagePullBackOff`
- [ ] Check image pull secret is configured for private registries
- [ ] Verify resource requests can be satisfied: check for `Insufficient cpu/memory`
- [ ] Check node selector and affinity rules match available nodes
- [ ] Verify taints on nodes match pod tolerations
- [ ] Check if namespace has ResourceQuota that is exhausted
- [ ] Verify ConfigMap and Secret references exist in the same namespace
- [ ] Check PVC is bound if pod uses PersistentVolumeClaim

### CrashLoopBackOff
- [ ] Get current logs: `kubectl logs <pod-name> -n <namespace>`
- [ ] Get previous container logs: `kubectl logs <pod-name> --previous -n <namespace>`
- [ ] Check exit code: `kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'`
- [ ] Exit code 137 = OOMKilled (memory limit exceeded)
- [ ] Exit code 1 = Application error (check application logs)
- [ ] Exit code 139 = Segmentation fault
- [ ] Check liveness probe configuration — may be too aggressive
- [ ] Verify startup probe is configured for slow-starting applications
- [ ] Check environment variables and configuration are correct
- [ ] Verify the container command and entrypoint are correct

### OOMKilled
- [ ] Check memory limit: `kubectl get pod <pod-name> -o jsonpath='{.spec.containers[0].resources.limits.memory}'`
- [ ] Check actual memory usage: `kubectl top pod <pod-name>`
- [ ] Review application memory usage patterns
- [ ] Check for memory leaks in application
- [ ] Consider increasing memory limit or using VPA
- [ ] Check if JVM heap settings are appropriate for container limits

### Pending Pods
- [ ] Check scheduler events: `kubectl describe pod <pod-name> | grep -A 10 Events`
- [ ] Verify node capacity: `kubectl describe nodes | grep -A 5 "Allocated resources"`
- [ ] Check if nodes are cordoned: `kubectl get nodes`
- [ ] Verify PVC is bound (if applicable)
- [ ] Check node affinity and selector requirements
- [ ] Verify taints and tolerations are compatible
- [ ] Check if cluster autoscaler is enabled and functioning

---

## 🔍 Node Troubleshooting

### Node NotReady
- [ ] Check node conditions: `kubectl describe node <node-name> | grep -A 10 Conditions`
- [ ] SSH to node and check kubelet status: `systemctl status kubelet`
- [ ] Check kubelet logs: `journalctl -u kubelet -n 100`
- [ ] Verify container runtime is running: `systemctl status containerd`
- [ ] Check disk pressure: `df -h` on the node
- [ ] Check memory pressure: `free -h` on the node
- [ ] Check PID pressure: `cat /proc/sys/kernel/pid_max`
- [ ] Verify network connectivity from node to API server
- [ ] Check node certificates are not expired: `openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -dates`
- [ ] Verify CNI plugin is running on the node

### Node Resource Pressure
- [ ] Check disk usage: `kubectl describe node | grep -A 5 "Conditions"`
- [ ] Identify large images: `crictl images` on the node
- [ ] Clean up unused images: `crictl rmi --prune`
- [ ] Check for large log files: `du -sh /var/log/*`
- [ ] Review eviction thresholds in kubelet configuration

---

## 🔍 Networking Troubleshooting

### Service Not Reachable
- [ ] Verify service exists: `kubectl get svc <service-name> -n <namespace>`
- [ ] Check service endpoints: `kubectl get endpoints <service-name> -n <namespace>`
- [ ] Verify pod labels match service selector: `kubectl get pods --show-labels`
- [ ] Test DNS resolution from a pod: `kubectl exec -it <pod> -- nslookup <service-name>`
- [ ] Test direct pod connectivity: `kubectl exec -it <pod> -- curl <pod-ip>:<port>`
- [ ] Check NetworkPolicy is not blocking traffic
- [ ] Verify kube-proxy is running on nodes: `kubectl get pods -n kube-system | grep kube-proxy`
- [ ] Check iptables rules on node: `iptables -t nat -L | grep <service-name>`

### DNS Resolution Failures
- [ ] Check CoreDNS pods are running: `kubectl get pods -n kube-system -l k8s-app=kube-dns`
- [ ] Check CoreDNS logs: `kubectl logs -n kube-system -l k8s-app=kube-dns`
- [ ] Test DNS from a pod: `kubectl exec -it <pod> -- nslookup kubernetes.default`
- [ ] Check CoreDNS ConfigMap: `kubectl get configmap coredns -n kube-system -o yaml`
- [ ] Verify DNS policy in pod spec: `kubectl get pod <pod> -o jsonpath='{.spec.dnsPolicy}'`
- [ ] Check `/etc/resolv.conf` inside the pod

### Ingress Not Working
- [ ] Verify Ingress controller is running: `kubectl get pods -n ingress-nginx`
- [ ] Check Ingress resource: `kubectl describe ingress <ingress-name>`
- [ ] Verify backend service and port are correct
- [ ] Check Ingress controller logs for errors
- [ ] Verify TLS secret exists if HTTPS is configured
- [ ] Test service directly without Ingress

---

## 🔍 Storage Troubleshooting

### PVC Not Binding
- [ ] Check PVC status: `kubectl describe pvc <pvc-name>`
- [ ] Verify StorageClass exists: `kubectl get storageclass`
- [ ] Check provisioner pod is running
- [ ] Verify access mode compatibility with storage backend
- [ ] Check storage capacity is available
- [ ] Review provisioner logs for errors

### Volume Mount Failures
- [ ] Check pod events for volume mount errors
- [ ] Verify PVC is in Bound state
- [ ] Check if volume is already attached to another node (RWO limitation)
- [ ] Verify node has access to the storage backend
- [ ] Check CSI driver pods are running: `kubectl get pods -n kube-system | grep csi`

---

## 🔍 Control Plane Troubleshooting

### API Server Issues
- [ ] Check API server pod: `kubectl get pods -n kube-system | grep apiserver`
- [ ] Check API server logs: `kubectl logs -n kube-system kube-apiserver-<node>`
- [ ] Verify etcd is healthy: `etcdctl endpoint health`
- [ ] Check API server certificate expiry
- [ ] Monitor API server metrics for request latency

### etcd Issues
- [ ] Check etcd cluster health: `etcdctl endpoint health --cluster`
- [ ] Check etcd disk latency: `etcdctl check perf`
- [ ] Verify etcd quorum: `etcdctl endpoint status --cluster`
- [ ] Check etcd disk space: `df -h /var/lib/etcd`
- [ ] Review etcd logs for slow queries

---

## 🔍 Useful Diagnostic Commands

```bash
# Get all events sorted by time
kubectl get events --sort-by='.lastTimestamp' -A

# Get pod logs with timestamps
kubectl logs <pod> --timestamps=true

# Describe all pods in a namespace
kubectl describe pods -n <namespace>

# Check resource usage
kubectl top pods -A --sort-by=cpu
kubectl top nodes

# Get all non-running pods
kubectl get pods -A --field-selector=status.phase!=Running

# Check component status
kubectl get componentstatuses

# Debug with ephemeral container
kubectl debug -it <pod> --image=busybox --target=<container>

# Check RBAC permissions
kubectl auth can-i --list --as=system:serviceaccount:<namespace>:<sa-name>
```
