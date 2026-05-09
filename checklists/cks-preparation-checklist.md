# CKS (Certified Kubernetes Security Specialist) Exam Preparation Checklist

> A comprehensive preparation checklist for the Certified Kubernetes Security Specialist (CKS) exam.

---

## 📋 Exam Overview

| Detail | Information |
|--------|-------------|
| **Prerequisite** | Valid CKA certification |
| **Exam Duration** | 2 hours |
| **Format** | Performance-based (hands-on tasks) |
| **Passing Score** | 67% |
| **Environment** | Remote proctored, browser-based terminal |
| **Allowed Resources** | kubernetes.io/docs, docs.falco.org, aquasecurity.github.io/trivy |
| **Validity** | 2 years |

---

## 📋 Exam Domain Weights

| Domain | Weight |
|--------|--------|
| Cluster Setup | 10% |
| Cluster Hardening | 15% |
| System Hardening | 15% |
| Minimize Microservice Vulnerabilities | 20% |
| Supply Chain Security | 20% |
| Monitoring, Logging & Runtime Security | 20% |

---

## ✅ Domain 1: Cluster Setup (10%)

### Network Security
- [ ] Configure NetworkPolicy to restrict pod-to-pod communication
- [ ] Implement default-deny ingress and egress policies
- [ ] Restrict access to the Kubernetes dashboard
- [ ] Use Ingress with TLS termination
- [ ] Verify NetworkPolicy enforcement with CNI plugin

### CIS Benchmarks
- [ ] Run `kube-bench` against a cluster
- [ ] Interpret kube-bench output and identify failing checks
- [ ] Remediate common CIS benchmark failures
- [ ] Understand CIS benchmark categories (API server, etcd, kubelet, etc.)

### Ingress Security
- [ ] Configure TLS for Ingress resources
- [ ] Protect Ingress with authentication
- [ ] Understand Ingress controller security considerations

---

## ✅ Domain 2: Cluster Hardening (15%)

### RBAC
- [ ] Restrict access using RBAC with least privilege
- [ ] Audit and remove unnecessary ClusterRoleBindings
- [ ] Create minimal ServiceAccounts for applications
- [ ] Disable `automountServiceAccountToken` where not needed
- [ ] Use `kubectl auth can-i` for permission verification

### API Server Hardening
- [ ] Disable anonymous authentication: `--anonymous-auth=false`
- [ ] Enable audit logging with appropriate policy
- [ ] Restrict API server access using firewall rules
- [ ] Configure API server flags for security
- [ ] Understand and configure admission controllers

### Upgrade Kubernetes
- [ ] Upgrade Kubernetes to the latest patch version
- [ ] Understand the importance of keeping clusters patched

---

## ✅ Domain 3: System Hardening (15%)

### OS Hardening
- [ ] Minimize host OS footprint (remove unnecessary packages)
- [ ] Disable unused kernel modules
- [ ] Configure appropriate sysctl parameters
- [ ] Restrict SSH access to nodes

### AppArmor
- [ ] Understand AppArmor profiles and modes (enforce, complain, disabled)
- [ ] Apply AppArmor profiles to containers using annotations
- [ ] Verify AppArmor profile is active: `aa-status`
- [ ] Create basic AppArmor profiles

### Seccomp
- [ ] Understand seccomp profiles and their purpose
- [ ] Apply `RuntimeDefault` seccomp profile to pods
- [ ] Apply custom seccomp profiles stored on nodes
- [ ] Verify seccomp profile is applied

### Container Runtime Security
- [ ] Understand container runtime security features
- [ ] Know the difference between runc, gVisor, and Kata Containers
- [ ] Configure RuntimeClass for different security levels

---

## ✅ Domain 4: Minimize Microservice Vulnerabilities (20%)

### Pod Security Standards
- [ ] Apply Pod Security Standards using namespace labels
- [ ] Understand `Privileged`, `Baseline`, and `Restricted` levels
- [ ] Migrate workloads to comply with `Restricted` policy
- [ ] Use `--dry-run=server` to test PSS impact before enforcement

### Security Contexts
- [ ] Configure `runAsNonRoot: true`
- [ ] Set specific `runAsUser` and `runAsGroup`
- [ ] Configure `allowPrivilegeEscalation: false`
- [ ] Set `readOnlyRootFilesystem: true`
- [ ] Drop all capabilities: `capabilities.drop: ["ALL"]`
- [ ] Add only required capabilities

### OPA/Gatekeeper
- [ ] Deploy OPA/Gatekeeper
- [ ] Create ConstraintTemplates using Rego
- [ ] Create Constraints from templates
- [ ] Test policies in audit mode before enforcement
- [ ] Understand Gatekeeper's `dryrun` enforcement action

### Kyverno
- [ ] Deploy Kyverno
- [ ] Create Kyverno policies for pod security
- [ ] Understand `validate`, `mutate`, and `generate` policy types
- [ ] Test Kyverno policies before enforcement

### Secrets Management
- [ ] Understand Kubernetes Secret limitations
- [ ] Configure etcd encryption at rest for Secrets
- [ ] Use external secrets management (Vault integration concepts)

---

## ✅ Domain 5: Supply Chain Security (20%)

### Image Security
- [ ] Scan images using Trivy: `trivy image <image>`
- [ ] Interpret Trivy vulnerability reports
- [ ] Understand image vulnerability severity levels
- [ ] Configure admission policies to block vulnerable images

### Image Signing & Verification
- [ ] Sign images using Cosign: `cosign sign <image>`
- [ ] Verify image signatures: `cosign verify <image>`
- [ ] Create Kyverno policy to enforce image signing
- [ ] Understand the concept of image provenance

### Admission Controllers for Supply Chain
- [ ] Configure `ImagePolicyWebhook` admission controller
- [ ] Understand how to restrict image registries using admission policies
- [ ] Create policies that only allow images from trusted registries

### Static Analysis
- [ ] Use `kubesec` to scan Kubernetes manifests
- [ ] Use `conftest` with OPA policies for manifest validation
- [ ] Understand SBOM concepts

---

## ✅ Domain 6: Monitoring, Logging & Runtime Security (20%)

### Falco
- [ ] Deploy Falco as a DaemonSet
- [ ] Understand Falco rule structure (rule, condition, output, priority)
- [ ] Write custom Falco rules
- [ ] Identify and respond to Falco alerts
- [ ] Know built-in Falco rules for common attack patterns
- [ ] Configure Falco output channels (syslog, file, webhook)

### Audit Logging
- [ ] Configure Kubernetes audit policy
- [ ] Understand audit policy levels: None, Metadata, Request, RequestResponse
- [ ] Configure audit log backend (file or webhook)
- [ ] Query audit logs to find specific events
- [ ] Identify suspicious activity in audit logs

### Immutability
- [ ] Understand the concept of immutable containers
- [ ] Configure `readOnlyRootFilesystem: true`
- [ ] Use `emptyDir` volumes for writable directories
- [ ] Enforce immutability using admission policies

---

## ✅ Key Tools to Master

| Tool | Purpose | Key Commands |
|------|---------|--------------|
| `kube-bench` | CIS benchmark scanning | `kube-bench run --targets master` |
| `trivy` | Image vulnerability scanning | `trivy image nginx:latest` |
| `falco` | Runtime security monitoring | `falco -r rules.yaml` |
| `cosign` | Image signing/verification | `cosign sign`, `cosign verify` |
| `kubesec` | Manifest security scoring | `kubesec scan pod.yaml` |
| `kubectl auth` | RBAC verification | `kubectl auth can-i --list` |
| `aa-status` | AppArmor status | `aa-status` |
| `etcdctl` | etcd operations | `etcdctl snapshot save` |

---

## ✅ Exam Tips

- [ ] CKA is a prerequisite — ensure it is valid before registering
- [ ] Practice writing Falco rules from scratch
- [ ] Know how to quickly apply seccomp and AppArmor profiles
- [ ] Practice etcd encryption configuration
- [ ] Know how to interpret `kube-bench` output and fix failures
- [ ] Practice Trivy image scanning and interpreting results
- [ ] Know Kyverno and OPA/Gatekeeper policy syntax
- [ ] Practice NetworkPolicy creation for complex scenarios
- [ ] Use `killer.sh` CKS simulator for exam practice
- [ ] Time yourself — security tasks can be time-consuming
