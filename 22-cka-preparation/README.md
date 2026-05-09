# CKA (Certified Kubernetes Administrator) Preparation Interview Questions

## Core Concepts

1. How do you create a pod with specific resource requests and limits using a YAML manifest, and what happens if you omit resource requests?
2. What is the difference between `kubectl create` and `kubectl apply`, and which is preferred for managing resources declaratively?
3. How do you list all pods across all namespaces sorted by creation timestamp using a single `kubectl` command?
4. What is the process for creating a Deployment with 3 replicas and then scaling it to 5 replicas using both imperative and declarative approaches?
5. How do you expose a Deployment as a Service of type `NodePort` and verify that traffic is being routed correctly?
6. What is the difference between `kubectl get` and `kubectl describe`, and when would you use each?
7. How do you use `kubectl rollout` to check the status of a Deployment update and roll back if necessary?
8. What is the purpose of the `--dry-run=client` flag in `kubectl`, and how do you use it to generate YAML manifests?
9. How do you configure a pod to use a specific ServiceAccount, and what is the default ServiceAccount behavior?
10. What is the process for creating a ConfigMap from a file and mounting it as a volume in a pod?
11. How do you use `kubectl cp` to copy files to and from a running container?
12. What is the difference between `kubectl delete pod` and `kubectl delete pod --force --grace-period=0`?
13. How do you use `kubectl get` with custom output formats (`-o json`, `-o yaml`, `-o wide`, `-o jsonpath`)?
14. What is the process for creating a Secret from literal values and referencing it as environment variables in a pod?
15. How do you use `kubectl label` and `kubectl annotate` to add metadata to existing resources?

## Intermediate Concepts

1. How do you configure a multi-container pod with a shared volume between the containers?
2. What is the process for creating a PersistentVolume and PersistentVolumeClaim and mounting the PVC in a pod?
3. How do you configure node affinity to schedule a pod only on nodes with a specific label?
4. What is the process for creating a NetworkPolicy that allows ingress traffic only from pods with a specific label?
5. How do you use `kubectl exec` to run commands in a running container and debug application issues?
6. What is the process for upgrading a Kubernetes cluster from one minor version to the next using `kubeadm`?
7. How do you back up and restore etcd in a Kubernetes cluster?
8. What is the process for adding a new worker node to an existing cluster using `kubeadm join`?
9. How do you configure a pod with an init container that runs a database migration before the main container starts?
10. What is the process for creating a Role and RoleBinding to grant a user access to specific resources in a namespace?

## Advanced Concepts

1. How do you troubleshoot a cluster where the API server is not responding, starting from SSH access to the control plane?
2. What is the process for replacing a failed control plane node in an HA cluster?
3. How do you configure the Kubernetes scheduler to use a custom scheduling profile?
4. What is the process for implementing etcd encryption at rest for Kubernetes Secrets?
5. How do you configure a cluster with multiple StorageClasses and set one as the default?

## Scenario-Based Questions

1. You are given a cluster where several pods are in `Pending` state. Walk through your complete diagnostic and remediation process using only `kubectl` commands.
2. A Deployment is failing to roll out. The new pods are in `CrashLoopBackOff`. How do you diagnose the issue and roll back to the previous version?
3. You need to drain a node for maintenance, but a pod with no PDB is blocking the drain. How do you handle this situation?
4. A namespace has hit its ResourceQuota limit. How do you identify which resources are consuming the quota and safely increase the limit?
5. You need to create a ClusterRole that allows read access to all resources in all API groups and bind it to a specific user. How do you implement this?

## Troubleshooting Questions

1. A node is in `NotReady` state. Using only `kubectl` and SSH access, how do you diagnose and resolve the issue?
2. A pod is stuck in `ContainerCreating` state. How do you identify whether the issue is related to image pulling, volume mounting, or network configuration?
3. After applying a NetworkPolicy, pods in a namespace cannot communicate with each other. How do you debug and fix the policy?
4. The `kube-dns` service is not resolving service names. How do you diagnose and restore DNS functionality?
5. A StatefulSet is not creating pods after scaling up. How do you identify whether the issue is with storage, scheduling, or the StatefulSet configuration?

## Security Questions

1. How do you configure a pod to run as a non-root user with a read-only root filesystem using security contexts?
2. What is the process for creating a ServiceAccount with minimal permissions for an application that only needs to read ConfigMaps?
3. How do you use `kubectl auth can-i` to verify RBAC permissions for a specific user or ServiceAccount?

## Monitoring & Observability Questions

1. How do you use `kubectl top` to identify the pods consuming the most CPU and memory in a namespace?
2. What `kubectl` commands would you use to monitor the health of cluster components and identify failing controllers?

## Automation & GitOps Questions

1. How do you use `kubectl` with `--watch` and `--field-selector` to monitor specific resource state changes in a CI/CD pipeline?
2. What is the process for using `kubectl apply -f` with a directory of manifests and ensuring they are applied in the correct order?

## Real-Time Production Issues

1. During the CKA exam, you are asked to fix a broken cluster where the kubelet is not running on a worker node. Walk through your diagnostic and repair process.
2. You need to perform an etcd backup and then restore it to a specific snapshot. Walk through the complete procedure including verification.
3. A cluster has a misconfigured RBAC policy that is preventing the scheduler from placing pods. How do you identify and fix the RBAC issue?
