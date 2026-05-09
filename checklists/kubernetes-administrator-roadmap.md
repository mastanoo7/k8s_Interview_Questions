# Kubernetes Administrator Learning Roadmap

> A structured, progressive learning path for becoming a proficient Kubernetes Administrator, Platform Engineer, or SRE.

---

## 🗺️ Phase 1: Foundations (Weeks 1–4)

### 1.1 Linux & Container Fundamentals
- [ ] Linux process management, namespaces, and cgroups
- [ ] Container concepts: images, layers, registries
- [ ] Docker basics: build, run, push, pull
- [ ] Container networking fundamentals
- [ ] Container storage fundamentals

### 1.2 Kubernetes Architecture
- [ ] Control plane components: API server, etcd, scheduler, controller manager
- [ ] Worker node components: kubelet, kube-proxy, container runtime
- [ ] Kubernetes networking model
- [ ] Kubernetes object model: pods, services, volumes
- [ ] kubectl installation and basic usage

### 1.3 Core Kubernetes Objects
- [ ] Pods and pod lifecycle
- [ ] Deployments and ReplicaSets
- [ ] Services (ClusterIP, NodePort, LoadBalancer)
- [ ] ConfigMaps and Secrets
- [ ] Namespaces and resource organization

---

## 🗺️ Phase 2: Core Administration (Weeks 5–8)

### 2.1 Cluster Installation & Management
- [ ] kubeadm cluster installation
- [ ] Managed Kubernetes services (EKS/AKS/GKE) overview
- [ ] Node management: add, drain, cordon, uncordon
- [ ] Cluster upgrades with kubeadm
- [ ] Certificate management and renewal

### 2.2 Workloads & Scheduling
- [ ] StatefulSets for stateful applications
- [ ] DaemonSets for node-level workloads
- [ ] Jobs and CronJobs for batch processing
- [ ] Taints, tolerations, and node affinity
- [ ] Resource requests, limits, and QoS classes

### 2.3 Storage
- [ ] PersistentVolumes and PersistentVolumeClaims
- [ ] StorageClasses and dynamic provisioning
- [ ] CSI drivers and volume lifecycle
- [ ] Volume snapshots and backup strategies

### 2.4 Networking
- [ ] CNI plugins: Calico, Flannel, Cilium
- [ ] Service networking and kube-proxy
- [ ] Ingress controllers and Ingress resources
- [ ] NetworkPolicy for pod-level segmentation
- [ ] CoreDNS configuration and troubleshooting

---

## 🗺️ Phase 3: Security & Configuration (Weeks 9–12)

### 3.1 Kubernetes Security
- [ ] RBAC: Roles, ClusterRoles, Bindings
- [ ] ServiceAccounts and token management
- [ ] Pod Security Standards (Privileged/Baseline/Restricted)
- [ ] Admission controllers and webhooks
- [ ] Secrets management and encryption at rest

### 3.2 Configuration Management
- [ ] Advanced ConfigMap and Secret patterns
- [ ] Downward API usage
- [ ] ResourceQuotas and LimitRanges
- [ ] Horizontal and Vertical Pod Autoscaling

### 3.3 Observability
- [ ] Metrics Server and kubectl top
- [ ] Prometheus and Grafana deployment
- [ ] kube-state-metrics and Node Exporter
- [ ] Logging with Fluentd/Fluent Bit
- [ ] Alertmanager configuration

---

## 🗺️ Phase 4: Advanced Operations (Weeks 13–16)

### 4.1 Advanced Cluster Administration
- [ ] etcd backup and restore procedures
- [ ] HA cluster design and implementation
- [ ] Cluster autoscaler configuration
- [ ] Multi-cluster management strategies
- [ ] Disaster recovery planning

### 4.2 Helm & Package Management
- [ ] Helm chart structure and templating
- [ ] Chart development and testing
- [ ] Kustomize for environment management
- [ ] Helm in CI/CD pipelines

### 4.3 GitOps & CI/CD
- [ ] GitOps principles and workflows
- [ ] Argo CD installation and configuration
- [ ] FluxCD basics
- [ ] CI/CD pipeline design for Kubernetes
- [ ] Progressive delivery strategies

---

## 🗺️ Phase 5: Platform Engineering & SRE (Weeks 17–20)

### 5.1 Service Mesh
- [ ] Istio architecture and installation
- [ ] Traffic management with VirtualService and DestinationRule
- [ ] mTLS configuration and enforcement
- [ ] Service mesh observability

### 5.2 Cloud Kubernetes
- [ ] EKS deep dive: node groups, IRSA, add-ons
- [ ] AKS deep dive: node pools, managed identity, networking
- [ ] GKE deep dive: Autopilot, Workload Identity, GKE Dataplane V2
- [ ] Multi-cloud and hybrid Kubernetes strategies

### 5.3 SRE Practices
- [ ] SLI/SLO/SLA definition and implementation
- [ ] Error budget management
- [ ] Chaos engineering with Chaos Mesh or LitmusChaos
- [ ] Incident management and postmortems
- [ ] Capacity planning and performance optimization

### 5.4 Infrastructure as Code
- [ ] Terraform for Kubernetes cluster provisioning
- [ ] Cluster API for declarative cluster management
- [ ] Ansible for node configuration
- [ ] IaC best practices and GitOps integration

---

## 🗺️ Phase 6: Security Specialization (Weeks 21–24)

### 6.1 Advanced Security
- [ ] CIS Kubernetes Benchmark implementation
- [ ] Runtime security with Falco
- [ ] Image scanning with Trivy
- [ ] OPA/Gatekeeper policy enforcement
- [ ] Kyverno policy management
- [ ] Supply chain security (SLSA, Cosign, SBOM)

### 6.2 Compliance & Auditing
- [ ] Kubernetes audit logging configuration
- [ ] Compliance frameworks (SOC 2, PCI-DSS, HIPAA)
- [ ] Security incident response procedures
- [ ] Vulnerability management program

---

## 📚 Certification Preparation

### CKA (Certified Kubernetes Administrator)
- [ ] Complete all Phase 1–4 topics
- [ ] Practice with killer.sh or KodeKloud
- [ ] Time yourself on hands-on tasks
- [ ] Review cluster administration and troubleshooting
- [ ] Practice etcd backup/restore under time pressure

### CKS (Certified Kubernetes Security Specialist)
- [ ] Complete CKA first (prerequisite)
- [ ] Complete Phase 6 security topics
- [ ] Practice with security-focused labs
- [ ] Review CIS benchmarks and kube-bench
- [ ] Practice Falco rule writing and Trivy scanning

### CKAD (Certified Kubernetes Application Developer)
- [ ] Complete Phase 1–2 topics
- [ ] Focus on application design patterns
- [ ] Practice Helm chart development
- [ ] Practice multi-container pod patterns
- [ ] Time yourself on YAML creation tasks

---

## 🛠️ Recommended Tools to Master

| Category | Tools |
|----------|-------|
| CLI | kubectl, helm, kustomize, kubectx, kubens |
| Monitoring | Prometheus, Grafana, Alertmanager, Loki |
| Security | Falco, Trivy, kube-bench, OPA/Gatekeeper |
| GitOps | Argo CD, FluxCD |
| IaC | Terraform, Ansible, Cluster API |
| Debugging | kubectl debug, stern, k9s, lens |
| Service Mesh | Istio, Linkerd |
| CI/CD | GitHub Actions, Tekton, Argo Workflows |

---

## 📖 Key Documentation References

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)
- [CKA Exam Curriculum](https://github.com/cncf/curriculum)
- [CKS Exam Curriculum](https://github.com/cncf/curriculum)
- [CKAD Exam Curriculum](https://github.com/cncf/curriculum)
- [CNCF Landscape](https://landscape.cncf.io/)
