# Configuration Management Interview Questions

## Core Concepts

1. What is a Kubernetes ConfigMap, and how does it decouple configuration data from container images?
2. What are the three ways to consume a ConfigMap in a pod, and what are the trade-offs of each approach?
3. How does a Kubernetes Secret differ from a ConfigMap in terms of storage, encoding, and access control?
4. What are the different Secret types in Kubernetes (e.g., `Opaque`, `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`), and when is each used?
5. How does the Downward API allow pods to access metadata about themselves, and what information can be exposed?
6. What is the difference between setting environment variables from a ConfigMap using `envFrom` versus `valueFrom`?
7. How do resource requests and limits differ, and what happens to a container that exceeds its memory limit versus its CPU limit?
8. What is a ResourceQuota, and how does it enforce aggregate resource consumption limits within a namespace?
9. What is a LimitRange, and how does it set default and maximum resource constraints for individual containers in a namespace?
10. How do you update a ConfigMap that is mounted as a volume in a running pod, and how long does it take for the change to propagate?
11. What is the difference between `resources.requests` and `resources.limits` in terms of scheduling and Quality of Service (QoS) class assignment?
12. What are the three Kubernetes QoS classes (`Guaranteed`, `Burstable`, `BestEffort`), and how does the kubelet use them during resource pressure?
13. How do you reference a specific key from a ConfigMap as an environment variable rather than mounting the entire ConfigMap?
14. What is the `immutable` field on ConfigMaps and Secrets, and what are the operational benefits of using immutable configurations?
15. How does Kubernetes handle ConfigMap and Secret updates for pods that consume them as environment variables versus volume mounts?

## Intermediate Concepts

1. How do you manage environment-specific configurations (dev, staging, prod) for the same application using ConfigMaps without duplicating manifests?
2. What is the External Secrets Operator, and how does it synchronize secrets from external vaults into Kubernetes Secrets?
3. How do you implement configuration versioning for ConfigMaps to enable rollback of configuration changes?
4. What is the impact of setting CPU limits on Java or Go applications, and how does CPU throttling differ from memory OOM behavior?
5. How do you configure namespace-level default resource requests and limits using LimitRange to prevent unbounded resource consumption?
6. What is the `projected` volume type, and how does it allow combining multiple sources (ConfigMap, Secret, ServiceAccount token) into a single mount?
7. How do you use the Downward API to expose pod labels and annotations as environment variables for dynamic configuration?
8. What are the size limits for ConfigMaps and Secrets in Kubernetes, and how do you handle configurations that exceed these limits?
9. How do you enforce resource quotas across multiple namespaces in a multi-tenant cluster without creating per-namespace quotas manually?
10. What is the difference between `cpu: "1"` and `cpu: "1000m"` in resource specifications, and how does fractional CPU allocation work?

## Advanced Concepts

1. How would you design a configuration management strategy for a large-scale Kubernetes platform with hundreds of microservices and multiple environments?
2. What are the security implications of storing database passwords in Kubernetes Secrets, and how do you implement a more secure alternative using sealed secrets or external vaults?
3. How does the Kubernetes resource model interact with Linux cgroups v2, and what changes in behavior should you expect when migrating from cgroups v1?
4. How do you implement dynamic configuration reloading in an application without pod restarts using ConfigMap volume mounts and inotify?
5. What is the impact of ResourceQuota on namespace-level operations, and how do you handle quota exhaustion in a production environment?

## Scenario-Based Questions

1. A production application is being throttled due to CPU limits set too low. The application team wants to remove CPU limits entirely. How do you balance performance needs with cluster stability?
2. A ConfigMap update is not being reflected in running pods even after 5 minutes. The ConfigMap is mounted as a volume. What are the possible causes?
3. A namespace has hit its ResourceQuota limit, blocking new deployments. How do you triage which workloads are consuming the most resources and safely increase the quota?
4. You need to migrate 50 application secrets from hardcoded environment variables to an external secrets manager. How do you plan and execute this migration with zero downtime?
5. A developer has accidentally included a database password in a ConfigMap instead of a Secret. How do you remediate this, and what processes do you put in place to prevent recurrence?

## Troubleshooting Questions

1. A pod fails to start with `CreateContainerConfigError`. The pod spec references a ConfigMap that exists. What are the possible causes?
2. Environment variables from a Secret are not being updated in a running pod after the Secret is modified. Why, and how do you force the update?
3. A container is being OOMKilled repeatedly despite the application reporting low memory usage. What could cause this discrepancy?
4. A ResourceQuota is blocking pod creation even though the namespace appears to have available resources. How do you diagnose quota accounting issues?
5. A pod's resource requests are set very low, causing it to be scheduled on an already-overloaded node. How do you identify and fix resource request misconfiguration across a namespace?

## Security Questions

1. How do you prevent developers from creating Secrets with weak or non-compliant values using admission policies?
2. What are the risks of using `envFrom` to inject an entire ConfigMap or Secret as environment variables, and how do you mitigate them?
3. How do you implement Secret rotation for database credentials without causing application downtime?

## Monitoring & Observability Questions

1. How do you monitor resource utilization versus requests and limits across all pods in a namespace to identify over-provisioned or under-provisioned workloads?
2. What alerts would you configure to detect ResourceQuota exhaustion before it blocks new deployments?

## Automation & GitOps Questions

1. How do you manage ConfigMaps and Secrets as code in a GitOps workflow while keeping sensitive values out of the Git repository?
2. How would you use Kustomize to manage environment-specific ConfigMap overlays across multiple clusters?

## Real-Time Production Issues

1. A production deployment is failing because a referenced Secret does not exist in the target namespace after a cluster migration. How do you quickly restore service while implementing a long-term fix?
2. Multiple pods across a namespace are being OOMKilled simultaneously after a traffic spike. The LimitRange has a maximum memory limit that is too low for peak load. How do you respond?
3. A configuration change in a ConfigMap has caused application errors across 20 pods. How do you roll back the ConfigMap change and verify that all pods have picked up the previous configuration?
