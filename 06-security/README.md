# Security Interview Questions

## Core Concepts

1. How does Kubernetes RBAC work, and what are the four key API objects used to define and bind permissions?
2. What is the difference between a `Role` and a `ClusterRole`, and when would you use a `RoleBinding` versus a `ClusterRoleBinding`?
3. How does Kubernetes authenticate users, and what are the supported authentication mechanisms in a production cluster?
4. What is a Kubernetes ServiceAccount, and how does it differ from a user account in terms of authentication and usage?
5. How do admission controllers work in the Kubernetes request lifecycle, and what is the order of execution relative to authentication and authorization?
6. What are Pod Security Standards (PSS), and what are the three policy levels: `Privileged`, `Baseline`, and `Restricted`?
7. How does Kubernetes Secrets management work, and what are the security limitations of storing secrets as base64-encoded values in etcd?
8. What is the difference between a mutating admission webhook and a validating admission webhook?
9. How do you configure TLS for communication between Kubernetes components, and which component pairs require mutual TLS?
10. What is the principle of least privilege as applied to Kubernetes RBAC, and how do you audit existing permissions for over-provisioning?
11. How does the `automountServiceAccountToken` field work, and why should it be set to `false` for pods that don't need API access?
12. What is the difference between image pull secrets and registry credentials, and how do you configure them for private registries?
13. How do security contexts at the pod level and container level interact, and which takes precedence?
14. What is OPA/Gatekeeper, and how does it extend Kubernetes policy enforcement beyond what native admission controllers provide?
15. How does Kyverno differ from OPA/Gatekeeper in its approach to Kubernetes policy management?

## Intermediate Concepts

1. How do you implement just-in-time (JIT) access to Kubernetes clusters using tools like Teleport or Pinniped?
2. What is the Kubernetes TokenRequest API, and how does it enable short-lived, audience-bound service account tokens?
3. How do you configure external secrets management using HashiCorp Vault or AWS Secrets Manager with Kubernetes?
4. What is the difference between `allowPrivilegeEscalation: false` and `readOnlyRootFilesystem: true` in a container security context?
5. How do you audit Kubernetes RBAC permissions to identify service accounts with excessive cluster-wide privileges?
6. What is the `seccomp` profile, and how do you apply a custom seccomp profile to restrict system calls for a container?
7. How do you implement image signing and verification in a Kubernetes cluster using Cosign and policy enforcement?
8. What is the `AppArmor` profile in Kubernetes, and how does it provide mandatory access control for containers?
9. How do you configure Kubernetes audit logging to capture sensitive operations like secret access and privilege escalation?
10. What is the difference between network-level encryption (mTLS) and application-level encryption for pod-to-pod communication?

## Advanced Concepts

1. How would you design a multi-tenant Kubernetes cluster with strong security isolation between tenants using namespaces, RBAC, NetworkPolicy, and admission controllers?
2. What is the supply chain security threat model for Kubernetes, and how do you implement controls at each stage from code to runtime?
3. How does the Kubernetes API server handle impersonation, and what are the security risks of granting impersonation permissions?
4. What is the difference between workload identity federation and static service account keys for cloud provider authentication from Kubernetes pods?
5. How do you implement a zero-trust security model for a Kubernetes cluster, covering identity, network, and workload security?

## Scenario-Based Questions

1. A security audit reveals that a service account in the `default` namespace has `cluster-admin` privileges. How do you safely remediate this without disrupting running workloads?
2. You discover that a pod is running as root and has mounted the host filesystem. What immediate containment actions do you take, and how do you prevent this in the future?
3. A developer requests access to `kubectl exec` into production pods for debugging. How do you grant this access with appropriate guardrails and audit logging?
4. Your cluster's secrets are stored unencrypted in etcd. Walk through the process of enabling encryption at rest without disrupting existing workloads.
5. An OPA/Gatekeeper policy is blocking all new pod deployments in production. How do you diagnose the policy conflict and implement an emergency exception?

## Troubleshooting Questions

1. A pod is failing to start with `Error: container has runAsNonRoot and image will run as root`. How do you resolve this while maintaining security compliance?
2. A validating webhook is timing out and blocking all deployments in a namespace. What is your immediate remediation, and how do you prevent webhook availability from becoming a single point of failure?
3. After applying a new Pod Security Standard to a namespace, existing pods are evicted. How do you assess the impact and safely re-enable the policy?
4. A service account token mounted in a pod is being rejected by the API server with a `401 Unauthorized` error. What are the possible causes?
5. RBAC permissions appear correct, but a user still cannot perform an action. How do you use `kubectl auth can-i` and audit logs to diagnose the issue?

## Security Questions

1. How do you implement network segmentation between the control plane and worker nodes to prevent lateral movement in a compromised cluster?
2. What are the risks of using `hostNetwork: true` in a pod spec, and how do you enforce restrictions using admission policies?
3. How do you detect and respond to a container escape incident in a production Kubernetes cluster?

## Monitoring & Observability Questions

1. How do you configure Falco to detect suspicious runtime behavior in Kubernetes pods, and what rules would you enable for a production cluster?
2. What Kubernetes audit log events should trigger security alerts, and how do you integrate audit logs with a SIEM system?

## Automation & GitOps Questions

1. How do you enforce security policies as code using Kyverno or OPA/Gatekeeper in a GitOps pipeline, including policy testing before deployment?
2. How would you automate the rotation of Kubernetes secrets stored in an external vault without restarting application pods?

## Real-Time Production Issues

1. You receive an alert that a pod in production is making outbound connections to an unknown external IP. What is your incident response process, and how do you contain the threat?
2. A cluster-admin token has been accidentally committed to a public GitHub repository. What are your immediate containment and remediation steps?
3. Multiple pods are being evicted by the Pod Security Admission controller after a namespace label change. How do you restore service while maintaining the security posture?
