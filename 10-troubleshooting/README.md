# Troubleshooting Interview Questions

## Core Concepts

1. What is your systematic approach to troubleshooting a pod that is not starting, and in what order do you examine pod events, logs, and describe output?
2. What does the `CrashLoopBackOff` status indicate, and how does the exponential backoff mechanism affect your ability to capture logs?
3. What are the most common causes of a pod remaining in `Pending` state, and how do you differentiate between scheduling, resource, and admission failures?
4. How do you use `kubectl describe pod` output to identify the root cause of a pod failure, and what fields are most diagnostic?
5. What is the difference between `kubectl logs`, `kubectl logs --previous`, and accessing container logs directly on the node?
6. How do you use `kubectl events` to correlate cluster-level events with pod failures, and what event reasons indicate systemic issues?
7. What does an `OOMKilled` exit code (137) indicate, and how do you determine whether the OOM was caused by the container's own memory usage or a memory leak?
8. How do you troubleshoot a service that is not routing traffic to its pods, and what is the sequence of checks from service to endpoint to pod?
9. What tools and commands do you use to troubleshoot DNS resolution failures inside a Kubernetes pod?
10. How do you diagnose a node that is in `NotReady` state, and what are the most common causes at the kubelet, network, and OS level?
11. What is the `kubectl debug` command, and how does it differ from `kubectl exec` for troubleshooting running pods?
12. How do you troubleshoot a Kubernetes API server that is responding slowly or returning errors?
13. What are the key log files and locations you would examine on a Kubernetes node during a troubleshooting session?
14. How do you use `kubectl top pods` and `kubectl top nodes` to identify resource bottlenecks, and what are their limitations?
15. What is the difference between a pod's `Conditions` and its `Phase`, and how do you use both to assess pod health?

## Intermediate Concepts

1. How do you troubleshoot intermittent pod failures that do not produce consistent error messages or logs?
2. What is the process for diagnosing a `CreateContainerError` versus a `CreateContainerConfigError`, and what does each indicate?
3. How do you identify and resolve a deadlock situation where a namespace is stuck in `Terminating` due to finalizers on custom resources?
4. How do you diagnose and fix a situation where `kubectl exec` works but the application cannot make outbound network connections?
5. What is the process for troubleshooting a Kubernetes admission webhook that is causing deployment failures?
6. How do you diagnose etcd performance issues that are causing API server latency, and what metrics indicate etcd is the bottleneck?
7. What is the `kubectl alpha events` command, and how does it improve on the standard `kubectl get events` for troubleshooting?
8. How do you troubleshoot a Horizontal Pod Autoscaler that is not scaling despite high resource utilization?
9. What is the process for diagnosing a CNI plugin failure that causes some pods to lose network connectivity?
10. How do you use `kubectl get componentstatuses` and what does it tell you about cluster health?

## Advanced Concepts

1. How do you perform live debugging of a production pod without restarting it, using ephemeral containers and shared process namespaces?
2. What is the process for diagnosing a cluster-wide performance degradation that affects all workloads simultaneously?
3. How do you troubleshoot a situation where the cluster autoscaler is not scaling down nodes even though they appear underutilized?
4. What is the approach for diagnosing a split-brain scenario in an etcd cluster, and how do you safely recover?
5. How do you diagnose and resolve a situation where Kubernetes controllers are stuck in a reconciliation loop?

## Scenario-Based Questions

1. At 2 AM, you receive an alert that 80% of pods in a critical namespace are in `CrashLoopBackOff`. No recent deployments were made. Walk through your complete incident investigation process.
2. A developer reports that their application works in the development cluster but fails in production with connection timeout errors. Both clusters run the same manifests. How do you identify the environmental difference?
3. After a routine `kubectl apply` of a ConfigMap change, an application starts returning 500 errors. The pods are running and not restarting. How do you diagnose and roll back the change?
4. A node is consuming 100% CPU, causing all pods on it to experience latency. You cannot SSH to the node. How do you diagnose the issue and migrate workloads?
5. A PersistentVolumeClaim has been in `Pending` state for 2 hours in a cluster with dynamic provisioning. The StorageClass exists and has worked before. What is your diagnostic process?

## Troubleshooting Questions

1. A pod shows `Evicted` status. How do you determine the eviction reason, and how do you prevent recurrence?
2. `kubectl get nodes` shows all nodes as `Ready`, but pods are not being scheduled. What would you investigate?
3. A container is running but the application is not responding to health checks. The liveness probe is failing, causing repeated restarts. How do you debug the application without triggering more restarts?
4. After a cluster upgrade, a previously working Ingress resource is returning 502 errors. What components would you check?
5. A Job is not completing, and its pods are being repeatedly created and deleted. How do you diagnose whether this is an application error or a Kubernetes configuration issue?

## Security Questions

1. How do you investigate a suspected container escape or privilege escalation incident in a production Kubernetes cluster?
2. What audit log queries would you run to determine if an unauthorized user has accessed or modified cluster resources?
3. How do you detect and respond to a pod that is attempting to access the Kubernetes API server using a stolen service account token?

## Monitoring & Observability Questions

1. What is your approach to troubleshooting when you have no access to Prometheus or Grafana and must rely solely on `kubectl` commands?
2. How do you use Kubernetes events and audit logs together to reconstruct the sequence of events leading to a production incident?

## Automation & GitOps Questions

1. How do you implement automated remediation for common Kubernetes failures (e.g., CrashLoopBackOff, OOMKilled) using tools like Argo Events or custom operators?
2. How would you build a runbook automation system that triggers diagnostic scripts when specific Kubernetes alerts fire?

## Real-Time Production Issues

1. Your entire production cluster is unresponsive. `kubectl` commands hang indefinitely. You have SSH access to the nodes. Walk through your complete recovery procedure.
2. A critical microservice is experiencing a 50% error rate. Pods are running, endpoints are healthy, and no recent changes were deployed. How do you identify whether the issue is in the application, the network, or the infrastructure?
3. After a cloud provider network event, 30% of pods across the cluster have lost connectivity. Some pods are healthy, others are not. How do you triage and restore connectivity systematically?
