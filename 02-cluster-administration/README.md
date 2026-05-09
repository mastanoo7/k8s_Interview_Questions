# Cluster Administration Interview Questions

## Core Concepts

1. What are the prerequisites for bootstrapping a production-grade Kubernetes cluster using `kubeadm`, and what configuration options are critical for an HA setup?
2. How does `kubeadm init` configure the control plane components, and where are the generated certificates stored?
3. What is the difference between a stacked etcd topology and an external etcd topology in a highly available Kubernetes cluster?
4. How do you join a new worker node to an existing cluster using `kubeadm`, and what happens if the bootstrap token has expired?
5. What steps are involved in upgrading a Kubernetes cluster using `kubeadm`, and how do you minimize downtime during the process?
6. How does Kubernetes handle node registration, and what information does a node report to the API server upon joining?
7. What is the purpose of the `kubelet` configuration file, and which settings are critical for production node performance?
8. How do you safely drain a node before maintenance, and what is the difference between `kubectl drain` and `kubectl cordon`?
9. What is the role of the `kube-scheduler` configuration profile, and how can you customize scheduling behavior without replacing the default scheduler?
10. How do you manage Kubernetes cluster certificates, and what is the process for renewing certificates that are nearing expiration?
11. What is the significance of the `--pod-cidr` and `--service-cidr` flags during cluster initialization, and what happens if they overlap?
12. How does `etcd` leader election work, and what is the impact of losing quorum in a 3-node etcd cluster?
13. What are the key differences between managed Kubernetes services (EKS, AKS, GKE) and self-managed clusters in terms of administrative responsibilities?
14. How do you configure the Kubernetes API server audit logging, and what events should be captured in a production environment?
15. What is the process for removing a failed node from a Kubernetes cluster, and how do you ensure workloads are safely migrated?

## Intermediate Concepts

1. How do you perform an in-place upgrade of a multi-node Kubernetes cluster while maintaining application availability?
2. What is the `kubeadm` configuration API, and how do you use a `ClusterConfiguration` manifest to customize cluster initialization?
3. How do you configure `etcd` encryption at rest for Kubernetes secrets, and what are the operational implications?
4. What is the process for replacing a failed control plane node in an HA cluster without disrupting the remaining nodes?
5. How do you configure the Kubernetes API server to use an external identity provider for authentication?
6. What are `PodDisruptionBudgets`, and how do they interact with node drain operations during cluster maintenance?
7. How do you scale a Kubernetes cluster horizontally by adding new nodes, and what automation tools can streamline this process?
8. What is the role of the `node-problem-detector` DaemonSet, and how does it contribute to cluster health monitoring?
9. How do you configure resource reservations for system processes on Kubernetes nodes to prevent resource starvation?
10. What is the difference between cluster-level and namespace-level resource quotas, and how do they interact?

## Advanced Concepts

1. How would you design a multi-region, highly available Kubernetes control plane that tolerates the loss of an entire availability zone?
2. What are the trade-offs between running etcd on dedicated nodes versus co-locating it with control plane components in a production cluster?
3. How does the Kubernetes cluster autoscaler interact with cloud provider APIs, and what are the limitations when scaling down nodes with stateful workloads?
4. What is the process for migrating a self-managed Kubernetes cluster to a managed service (e.g., EKS) with zero downtime?
5. How do you implement cluster federation or multi-cluster management, and what are the operational challenges at scale?

## Scenario-Based Questions

1. Your production cluster needs to be upgraded from Kubernetes 1.27 to 1.29. Walk through your complete upgrade plan, including pre-upgrade validation, rollback strategy, and post-upgrade verification.
2. An etcd node has failed and the cluster has lost quorum. Describe your recovery procedure, including how you would restore from a backup if necessary.
3. You need to replace all worker nodes in a production cluster with new instances running an updated OS image. How would you execute this with zero application downtime?
4. A certificate in your cluster has expired, causing the API server to become unreachable. Walk through the emergency recovery process.
5. Your cluster autoscaler is not scaling down nodes even though they appear underutilized. What would you investigate to identify the root cause?

## Troubleshooting Questions

1. After a `kubeadm upgrade`, the `kubelet` on worker nodes is not starting. What are the most common causes, and how would you diagnose the issue?
2. The `etcd` cluster is reporting high disk I/O latency, causing API server timeouts. What steps would you take to diagnose and remediate this?
3. A node shows `MemoryPressure` condition in `kubectl describe node`. What are the immediate actions you would take, and how would you prevent recurrence?
4. After draining a node, some pods are not being rescheduled on other nodes. What conditions could prevent rescheduling, and how would you resolve them?
5. The cluster API server is rejecting requests with `429 Too Many Requests`. What is causing this, and how do you tune the API server to handle higher request rates?

## Security Questions

1. How do you restrict access to the `kubeadm` bootstrap token to prevent unauthorized nodes from joining the cluster?
2. What are the security implications of running the Kubernetes API server with `--anonymous-auth=true`, and how do you disable anonymous access?
3. How do you audit and rotate service account tokens in a production cluster to minimize the blast radius of a compromised token?

## Monitoring & Observability Questions

1. What metrics would you monitor on etcd to detect performance degradation before it impacts cluster stability?
2. How do you set up alerting for control plane component failures in a production Kubernetes cluster?

## Automation & GitOps Questions

1. How would you automate Kubernetes cluster provisioning using Terraform and `kubeadm` in a repeatable, idempotent manner?
2. What is Cluster API, and how does it enable declarative cluster lifecycle management?

## Real-Time Production Issues

1. Your production cluster's API server is unresponsive, and you cannot run `kubectl` commands. Walk through your recovery procedure, starting from SSH access to the control plane node.
2. During a rolling node upgrade, a node fails to rejoin the cluster after OS patching. The node shows `NotReady` status. What is your diagnostic and recovery process?
3. An etcd backup job has been failing silently for two weeks, and you now need to perform a cluster restore. How do you assess the situation and execute a safe recovery?
