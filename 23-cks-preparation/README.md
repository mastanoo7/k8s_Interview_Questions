# CKS (Certified Kubernetes Security Specialist) Preparation Interview Questions

## Core Concepts

1. What are the four domains of the CKS exam, and what percentage of the exam does each domain represent?
2. How do you use `kube-bench` to run CIS Kubernetes Benchmark checks against a cluster, and how do you interpret the results?
3. What is the difference between the `Restricted`, `Baseline`, and `Privileged` Pod Security Standard levels, and how do you enforce them using namespace labels?
4. How do you configure Kubernetes audit logging with a policy that captures secret access and privilege escalation events?
5. What is the process for enabling etcd encryption at rest, and how do you verify that secrets are being encrypted?
6. How do you use `kubectl auth can-i --list` to enumerate permissions for a ServiceAccount?
7. What is the difference between a `NetworkPolicy` that denies all ingress and one that denies all egress, and how do you implement both?
8. How do you configure a pod's security context to prevent privilege escalation and run as a specific non-root UID?
9. What is the process for scanning a container image using Trivy and interpreting the vulnerability report?
10. How do you configure a `seccomp` profile for a pod and verify that it is being applied by the container runtime?
11. What is the difference between `AppArmor` and `seccomp` in terms of what they restrict?
12. How do you use Falco to detect a container that is attempting to read sensitive files like `/etc/shadow`?
13. What is the process for creating an `ImagePolicyWebhook` admission controller to enforce image scanning policies?
14. How do you identify and remove unnecessary ClusterRoleBindings that grant excessive permissions?
15. What is the process for configuring the API server to disable anonymous authentication and enable audit logging?

## Intermediate Concepts

1. How do you implement a Kyverno policy that enforces that all pods must have a non-root user and a read-only root filesystem?
2. What is the process for configuring OPA/Gatekeeper with a constraint template that prevents privileged containers?
3. How do you implement image signing verification using Cosign and a Kyverno policy in a Kubernetes cluster?
4. What is the process for hardening a Kubernetes node by disabling unused kernel modules and configuring sysctl parameters?
5. How do you configure the Kubernetes API server to use OIDC authentication with an external identity provider?
6. What is the process for rotating a compromised ServiceAccount token and ensuring all pods using it are updated?
7. How do you implement a NetworkPolicy that implements microsegmentation between application tiers (frontend, backend, database)?
8. What is the process for auditing all ClusterRoles and Roles to identify overly permissive RBAC configurations?
9. How do you configure a pod to use a custom seccomp profile stored in a ConfigMap?
10. What is the process for implementing runtime security monitoring using Falco with custom rules for your application?

## Advanced Concepts

1. How do you implement a complete supply chain security pipeline that covers image signing, SBOM generation, and admission verification?
2. What is the process for hardening the Kubernetes API server by disabling insecure flags and enabling security features?
3. How do you implement a zero-trust network model in Kubernetes using a combination of NetworkPolicy, service mesh mTLS, and RBAC?
4. What is the process for detecting and responding to a container escape attempt using Falco and automated response actions?
5. How do you implement a multi-layer defense strategy that combines Pod Security Standards, OPA/Gatekeeper, and runtime security?

## Scenario-Based Questions

1. You discover that a pod in production is running as root with `allowPrivilegeEscalation: true`. How do you remediate this without causing a service outage?
2. A security scan reveals that a ServiceAccount has `cluster-admin` privileges and is mounted in a pod that is exposed to the internet. What are your immediate actions?
3. You need to implement a policy that prevents any pod from using `hostNetwork`, `hostPID`, or `hostIPC` across the entire cluster. How do you implement and enforce this?
4. Falco has detected that a container is running a cryptocurrency miner. What is your incident response process?
5. You need to demonstrate to an auditor that all Kubernetes API access is logged and that no privileged containers are running in production namespaces. How do you provide this evidence?

## Troubleshooting Questions

1. A pod is failing to start because the seccomp profile is not found on the node. How do you diagnose and resolve this?
2. An OPA/Gatekeeper constraint is blocking all pod deployments in a namespace. How do you identify the constraint and implement an emergency exception?
3. After enabling Pod Security Standards in `Restricted` mode, existing pods are being evicted. How do you identify which pods are non-compliant and fix them?
4. Falco is not generating alerts for a known malicious activity pattern. How do you verify that Falco is running correctly and the rule is properly configured?
5. A NetworkPolicy is supposed to block all egress traffic, but pods are still able to make external connections. How do you diagnose the policy enforcement issue?

## Security Questions

1. How do you implement a defense-in-depth strategy for a Kubernetes cluster that covers all layers from the API server to the container runtime?
2. What are the most critical security misconfigurations in Kubernetes that attackers exploit, and how do you detect and prevent each one?
3. How do you implement continuous compliance monitoring for CKS-relevant security controls using automated scanning tools?

## Monitoring & Observability Questions

1. How do you configure Kubernetes audit logging to capture all security-relevant events without overwhelming the storage backend?
2. What Falco rules would you enable for a production cluster to detect the most common Kubernetes attack patterns?

## Automation & GitOps Questions

1. How do you implement security policy as code using Kyverno with automated testing in a CI pipeline to prevent policy regressions?
2. How would you automate the CIS Kubernetes Benchmark assessment and generate compliance reports on a scheduled basis?

## Real-Time Production Issues

1. You receive an alert that a pod is attempting to access the Kubernetes API server using a token that belongs to a different namespace's ServiceAccount. How do you investigate and respond?
2. A critical CVE has been disclosed in the Kubernetes API server. How do you assess the exposure, implement mitigations, and plan the emergency patch?
3. An attacker has gained access to a pod and is attempting to use the mounted ServiceAccount token to escalate privileges. How do you detect this, contain the threat, and harden the cluster?
