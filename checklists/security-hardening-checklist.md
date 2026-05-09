# Kubernetes Security Hardening Checklist

> A production-grade security hardening checklist for Kubernetes clusters, aligned with CIS Kubernetes Benchmark and industry best practices.

---

## 🔒 API Server Hardening

### Authentication & Authorization
- [ ] Anonymous authentication is disabled: `--anonymous-auth=false`
- [ ] RBAC authorization mode is enabled: `--authorization-mode=Node,RBAC`
- [ ] AlwaysAllow authorization mode is NOT used
- [ ] Bootstrap token authentication is disabled after cluster setup
- [ ] OIDC or webhook authentication is configured for user access
- [ ] Service account token signing key is protected
- [ ] API server audit logging is enabled with an appropriate policy

### API Server Flags
- [ ] `--insecure-port=0` is set (disable HTTP)
- [ ] `--profiling=false` is set in production
- [ ] `--enable-admission-plugins` includes: `NodeRestriction,PodSecurity,ResourceQuota`
- [ ] `--tls-min-version=VersionTLS12` is set
- [ ] `--tls-cipher-suites` excludes weak ciphers
- [ ] `--service-account-lookup=true` is set
- [ ] `--request-timeout` is configured appropriately

---

## 🔒 etcd Hardening

- [ ] etcd is only accessible from the API server (not publicly exposed)
- [ ] etcd uses TLS for all client and peer communication
- [ ] etcd client certificate authentication is required
- [ ] etcd data directory has restrictive permissions: `chmod 700 /var/lib/etcd`
- [ ] Encryption at rest is enabled for Secrets
- [ ] etcd backup is automated and tested regularly
- [ ] etcd is running on dedicated nodes (not co-located with workloads)

---

## 🔒 kubelet Hardening

- [ ] Anonymous authentication is disabled: `authentication.anonymous.enabled: false`
- [ ] Webhook authentication is enabled: `authentication.webhook.enabled: true`
- [ ] Authorization mode is Webhook: `authorization.mode: Webhook`
- [ ] Read-only port is disabled: `--read-only-port=0`
- [ ] `--protect-kernel-defaults=true` is set
- [ ] `--event-qps=0` is set to disable event rate limiting (or set to appropriate value)
- [ ] `--rotate-certificates=true` is set for automatic certificate rotation
- [ ] `--tls-min-version=VersionTLS12` is set
- [ ] Streaming connection idle timeout is configured

---

## 🔒 RBAC Hardening

- [ ] No service accounts have `cluster-admin` ClusterRole unless absolutely necessary
- [ ] Default service account tokens are not automounted: `automountServiceAccountToken: false`
- [ ] Namespace-scoped Roles are used instead of ClusterRoles where possible
- [ ] `system:masters` group membership is restricted
- [ ] RBAC permissions are audited regularly for over-provisioning
- [ ] `kubectl auth can-i --list` is used to audit permissions
- [ ] Wildcard permissions (`*`) in Roles are avoided
- [ ] `escalate`, `bind`, and `impersonate` verbs are tightly controlled
- [ ] Service accounts are created per application with minimal permissions

---

## 🔒 Pod Security

### Pod Security Standards
- [ ] Pod Security Admission is enabled on the API server
- [ ] Production namespaces enforce `Restricted` or `Baseline` policy
- [ ] `Privileged` policy is only used for system namespaces
- [ ] Namespace labels are applied: `pod-security.kubernetes.io/enforce: restricted`

### Container Security Context
- [ ] `runAsNonRoot: true` is set for all containers
- [ ] `runAsUser` is set to a non-zero UID
- [ ] `allowPrivilegeEscalation: false` is set
- [ ] `readOnlyRootFilesystem: true` is set where possible
- [ ] `capabilities.drop: ["ALL"]` is set
- [ ] Only required capabilities are added back
- [ ] `privileged: false` is enforced
- [ ] `hostPID: false`, `hostIPC: false`, `hostNetwork: false` are enforced
- [ ] `hostPath` volumes are restricted or prohibited

### Seccomp & AppArmor
- [ ] Default seccomp profile is applied: `seccompProfile.type: RuntimeDefault`
- [ ] AppArmor profiles are applied where supported
- [ ] Custom seccomp profiles are used for sensitive workloads

---

## 🔒 Network Security

- [ ] Default-deny NetworkPolicy is applied to all production namespaces
- [ ] Ingress traffic is explicitly allowed only from required sources
- [ ] Egress traffic is explicitly allowed only to required destinations
- [ ] Cloud metadata API (169.254.169.254) access is blocked via NetworkPolicy
- [ ] mTLS is enforced between services (via service mesh or application-level TLS)
- [ ] Ingress controller is not running with host network access
- [ ] External access is only through controlled entry points (Ingress, LoadBalancer)

---

## 🔒 Secrets Management

- [ ] Secrets are encrypted at rest in etcd
- [ ] Secrets are not stored in container environment variables where possible (use volume mounts)
- [ ] External secrets manager is used (HashiCorp Vault, AWS Secrets Manager, etc.)
- [ ] Secret access is audited via Kubernetes audit logs
- [ ] Secrets are rotated regularly
- [ ] Sealed Secrets or SOPS is used for GitOps secret management
- [ ] No secrets are stored in container images or Dockerfiles

---

## 🔒 Image Security

- [ ] Images are pulled from trusted, private registries only
- [ ] Image pull policy is `Always` for mutable tags
- [ ] Image scanning is performed in CI pipeline (Trivy, Grype, Snyk)
- [ ] Critical and High CVEs block deployment
- [ ] Images are signed using Cosign
- [ ] Image signature verification is enforced via admission policy
- [ ] Base images are minimal (distroless, Alpine, or scratch)
- [ ] Images do not run as root
- [ ] No sensitive data is baked into images

---

## 🔒 Admission Control

- [ ] `PodSecurity` admission plugin is enabled
- [ ] `NodeRestriction` admission plugin is enabled
- [ ] OPA/Gatekeeper or Kyverno is deployed for custom policies
- [ ] Admission webhooks have `failurePolicy: Fail` for security-critical policies
- [ ] Webhook availability is monitored (webhook outage = security gap)
- [ ] Admission policies are tested in audit mode before enforcement

---

## 🔒 Audit Logging

- [ ] Audit logging is enabled on the API server
- [ ] Audit policy captures: secret access, privilege escalation, exec/attach, auth failures
- [ ] Audit logs are shipped to a SIEM or centralized log store
- [ ] Audit log retention meets compliance requirements
- [ ] Alerts are configured for suspicious audit events

---

## 🔒 Runtime Security

- [ ] Falco is deployed for runtime threat detection
- [ ] Falco rules cover: privilege escalation, reverse shells, sensitive file access
- [ ] Falco alerts are integrated with incident response tooling
- [ ] Container runtime is up to date and patched
- [ ] Node OS is hardened (unnecessary services disabled, kernel parameters tuned)
- [ ] CIS Kubernetes Benchmark is run regularly: `kube-bench`
- [ ] Vulnerability scanning of running containers is automated (Trivy Operator)

---

## 🔒 Supply Chain Security

- [ ] SBOM is generated for all container images
- [ ] Image provenance is verified before deployment
- [ ] CI/CD pipeline integrity is protected (signed commits, protected branches)
- [ ] Third-party Helm charts are reviewed before use
- [ ] Dependency scanning is performed for application code
- [ ] SLSA level 2 or higher is targeted for build provenance
