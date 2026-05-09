# Kubernetes Networking Checklist

> A comprehensive checklist for verifying, configuring, and troubleshooting Kubernetes networking in production environments.

---

## ✅ Cluster Network Configuration

### Initial Setup Verification
- [ ] Pod CIDR and Service CIDR are non-overlapping and correctly sized for expected scale
- [ ] CNI plugin is installed and all pods in `kube-system` are running
- [ ] `kube-proxy` pods are running on all nodes (or eBPF replacement is configured)
- [ ] CoreDNS pods are running with at least 2 replicas for HA
- [ ] Node-to-node connectivity is verified (ping between node IPs)
- [ ] Pod-to-pod connectivity across nodes is verified
- [ ] Pod-to-service connectivity is verified
- [ ] External-to-service connectivity is verified

### CNI Plugin Health
- [ ] CNI plugin DaemonSet pods are running on all nodes
- [ ] CNI configuration file exists on all nodes: `/etc/cni/net.d/`
- [ ] CNI binary is present: `/opt/cni/bin/`
- [ ] No IP address exhaustion in pod CIDR
- [ ] CNI plugin logs show no errors: `kubectl logs -n kube-system -l <cni-label>`

---

## ✅ Service Networking

### ClusterIP Services
- [ ] Service selector matches pod labels exactly (case-sensitive)
- [ ] Service port and targetPort are correctly configured
- [ ] Endpoints are populated: `kubectl get endpoints <service-name>`
- [ ] Service is reachable from within the cluster by DNS name
- [ ] Service is reachable by ClusterIP directly

### NodePort Services
- [ ] NodePort is in the valid range (default: 30000–32767)
- [ ] Firewall/security group allows traffic on the NodePort
- [ ] Service is reachable via `<node-ip>:<nodeport>` from outside the cluster
- [ ] `externalTrafficPolicy` is set appropriately (Cluster vs. Local)

### LoadBalancer Services
- [ ] Cloud load balancer is provisioned (check `EXTERNAL-IP` is not `<pending>`)
- [ ] Health check configuration matches pod readiness probe
- [ ] Security groups/firewall rules allow load balancer to reach nodes
- [ ] `externalTrafficPolicy: Local` is used if source IP preservation is needed
- [ ] Load balancer idle timeout is compatible with application connection timeouts

### Headless Services
- [ ] `clusterIP: None` is set in the service spec
- [ ] DNS returns individual pod IPs (not a single ClusterIP)
- [ ] Used with StatefulSets for stable network identities

---

## ✅ Ingress Configuration

### Ingress Controller
- [ ] Ingress controller is deployed and pods are running
- [ ] Ingress controller service has an external IP or NodePort
- [ ] Ingress controller has sufficient resources (CPU/memory)
- [ ] Ingress controller version is compatible with Kubernetes version
- [ ] Default backend is configured for unmatched requests

### Ingress Resources
- [ ] `ingressClassName` matches the deployed Ingress controller
- [ ] Host-based routing: hostname is correctly specified
- [ ] Path-based routing: paths and pathType are correctly configured
- [ ] Backend service name and port match the actual service
- [ ] TLS secret exists and contains valid certificate and key
- [ ] Certificate is not expired: `kubectl get secret <tls-secret> -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -dates`
- [ ] Annotations are correctly formatted for the specific Ingress controller

---

## ✅ DNS Configuration

### CoreDNS Health
- [ ] CoreDNS pods are running: `kubectl get pods -n kube-system -l k8s-app=kube-dns`
- [ ] CoreDNS has sufficient resources and is not being throttled
- [ ] CoreDNS ConfigMap is correctly configured: `kubectl get configmap coredns -n kube-system -o yaml`
- [ ] DNS resolution works for cluster-internal names
- [ ] DNS resolution works for external names
- [ ] Negative caching TTL is configured appropriately

### DNS Verification Commands
- [ ] Test internal DNS: `kubectl exec -it <pod> -- nslookup <service>.<namespace>.svc.cluster.local`
- [ ] Test cross-namespace DNS: `kubectl exec -it <pod> -- nslookup <service>.<other-namespace>.svc.cluster.local`
- [ ] Test external DNS: `kubectl exec -it <pod> -- nslookup google.com`
- [ ] Check DNS policy in pod: `kubectl get pod <pod> -o jsonpath='{.spec.dnsPolicy}'`

---

## ✅ NetworkPolicy

### Policy Design
- [ ] Default-deny policy is applied to all production namespaces
- [ ] Ingress policies explicitly allow required traffic sources
- [ ] Egress policies explicitly allow required traffic destinations
- [ ] DNS egress (port 53 UDP/TCP) is allowed for all pods that need DNS
- [ ] Kubernetes API server access is allowed for pods that need it
- [ ] Monitoring scrape traffic is allowed (Prometheus port)

### Policy Verification
- [ ] CNI plugin supports NetworkPolicy enforcement (Flannel does NOT by default)
- [ ] Test that blocked traffic is actually blocked
- [ ] Test that allowed traffic flows correctly
- [ ] Review policies for overly broad selectors (`{}` matches all pods)
- [ ] Verify `namespaceSelector` is used for cross-namespace policies

---

## ✅ Network Performance

### Baseline Metrics
- [ ] Pod-to-pod latency is within acceptable range
- [ ] Service-to-service latency is within acceptable range
- [ ] Network throughput meets application requirements
- [ ] No packet loss between nodes

### Performance Checks
- [ ] MTU is correctly configured for the network overlay
- [ ] No IP fragmentation occurring (check for MTU mismatch)
- [ ] `kube-proxy` mode is appropriate (iptables vs. IPVS vs. eBPF)
- [ ] IPVS is configured if cluster has >1000 services
- [ ] Connection tracking table is not exhausted: `conntrack -S`

---

## ✅ Cloud-Specific Networking

### AWS EKS
- [ ] VPC CNI plugin is up to date
- [ ] Sufficient ENI capacity on nodes for pod IP allocation
- [ ] Security groups allow pod-to-pod communication
- [ ] VPC DNS is enabled for the cluster VPC
- [ ] NAT gateway or VPC endpoints are configured for private clusters

### Azure AKS
- [ ] Azure CNI or kubenet is configured as expected
- [ ] Network security groups allow required traffic
- [ ] Azure DNS is configured for private clusters
- [ ] Outbound type (LoadBalancer vs. UserDefinedRouting) is correct

### GKE
- [ ] VPC-native networking is enabled
- [ ] Alias IP ranges are sufficient for pod scaling
- [ ] Firewall rules allow health check traffic from Google load balancers
- [ ] Private Google Access is enabled for private clusters

---

## ✅ Network Security

- [ ] NetworkPolicy is enforced by the CNI plugin
- [ ] No pods have `hostNetwork: true` unless explicitly required
- [ ] Ingress controller is not running with excessive privileges
- [ ] TLS is terminated at the Ingress controller or service mesh
- [ ] mTLS is enforced between services (if service mesh is used)
- [ ] Metadata API access (169.254.169.254) is restricted via NetworkPolicy
- [ ] Egress to internet is controlled and audited
