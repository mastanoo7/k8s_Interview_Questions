# Pods & Workloads Interview Questions

## Core Concepts

1. What is the difference between a Pod and a container in Kubernetes, and why is the Pod the fundamental unit of deployment?
2. How does the multi-container pod pattern work, and what are the three primary multi-container design patterns used in production?
3. What is the lifecycle of a Kubernetes pod, and what are the possible pod phase values and their meanings?
4. How do init containers differ from regular containers, and what guarantees does Kubernetes provide about their execution order?
5. What is the difference between a Deployment and a ReplicaSet, and why should you manage Deployments rather than ReplicaSets directly?
6. How does a StatefulSet differ from a Deployment in terms of pod identity, storage, and scaling behavior?
7. What is the purpose of a DaemonSet, and how does it handle node additions and removals in a dynamic cluster?
8. How do Kubernetes Jobs differ from Deployments in terms of completion semantics, and when would you use a Job over a Deployment?
9. What is the difference between a CronJob and a Job, and how does Kubernetes handle missed CronJob executions?
10. How does the Horizontal Pod Autoscaler (HPA) work, and what metrics sources can it use beyond CPU and memory?
11. What is the Vertical Pod Autoscaler (VPA), and what are the operational trade-offs between using VPA and HPA simultaneously?
12. How do pod restart policies (`Always`, `OnFailure`, `Never`) affect the behavior of different workload types?
13. What is a sidecar container pattern, and how does the new Kubernetes native sidecar feature (1.29+) improve lifecycle management?
14. How does Kubernetes handle pod termination, and what is the role of `terminationGracePeriodSeconds` in graceful shutdown?
15. What is the difference between `readinessProbe`, `livenessProbe`, and `startupProbe`, and how do misconfigured probes impact production availability?

## Intermediate Concepts

1. How do you configure a StatefulSet to perform ordered rolling updates while maintaining data consistency for a distributed database?
2. What is the `podManagementPolicy` field in a StatefulSet, and when would you use `Parallel` instead of `OrderedReady`?
3. How does the Deployment `maxSurge` and `maxUnavailable` configuration affect rolling update behavior, and how do you tune these for zero-downtime deployments?
4. What is the difference between `Recreate` and `RollingUpdate` deployment strategies, and when is `Recreate` appropriate in production?
5. How do you configure a Job with parallelism and completions to process a batch workload efficiently?
6. What is the `ttlSecondsAfterFinished` field on a Job, and why is it important for cluster hygiene?
7. How does the HPA scale-down stabilization window work, and how do you configure it to prevent flapping?
8. What is an ephemeral container, and how is it used for debugging running pods without restarting them?
9. How do you configure pod topology spread constraints to ensure workloads are distributed across availability zones?
10. What is the difference between `preStop` hook and `terminationGracePeriodSeconds`, and how do they work together for graceful shutdown?

## Advanced Concepts

1. How would you design a StatefulSet-based distributed database deployment that handles node failures without data loss, including storage and network identity considerations?
2. What are the limitations of the Kubernetes HPA when scaling based on custom metrics, and how do you implement KEDA as an alternative?
3. How does the Kubernetes pod eviction mechanism work, and what is the difference between eviction due to resource pressure versus preemption?
4. What is the impact of setting `terminationGracePeriodSeconds` to zero, and in what emergency scenarios might this be justified?
5. How do you implement a canary deployment using a single Deployment object versus using multiple Deployments with weighted traffic splitting?

## Scenario-Based Questions

1. A StatefulSet with 5 replicas needs to be scaled down to 3 replicas. One of the pods being removed has a PVC with critical data. Walk through the safe scale-down procedure and data preservation strategy.
2. Your application's Deployment is stuck in a rolling update with 2 pods in `Pending` state and 3 running the old version. What are the possible causes, and how do you diagnose and resolve this?
3. A CronJob is creating duplicate job runs because the previous execution is still running when the next schedule fires. How do you configure the CronJob to handle this, and what are the trade-offs?
4. You need to run a one-time database migration job before deploying a new application version. How would you orchestrate this using Kubernetes primitives to ensure the migration completes before the new pods start?
5. An HPA is configured but not scaling the deployment despite high CPU usage. Walk through your diagnostic process to identify why the autoscaler is not functioning.

## Troubleshooting Questions

1. A pod is stuck in `CrashLoopBackOff`. What is your systematic approach to diagnosing the root cause, and what commands would you use?
2. A pod is in `Pending` state for an extended period. What are the five most common causes, and how do you identify which one applies?
3. A Deployment rollout is stuck at 50% completion. How do you determine whether to wait, roll back, or force-complete the rollout?
4. Init containers are running successfully, but the main container immediately exits with code 137. What does this indicate, and how do you investigate?
5. A DaemonSet pod is not being scheduled on a specific node even though the node is `Ready`. What conditions could prevent DaemonSet pod placement?

## Security Questions

1. How do you configure a pod's security context to run as a non-root user and prevent privilege escalation?
2. What are the security risks of using `hostPID`, `hostNetwork`, and `hostIPC` in pod specs, and how do you enforce restrictions?
3. How do you prevent a compromised pod from accessing the Kubernetes API server via the default service account token?

## Monitoring & Observability Questions

1. How do you monitor pod restart counts and set up alerts for abnormal restart rates across all workloads in a namespace?
2. What metrics from `kube-state-metrics` are most useful for tracking Deployment and StatefulSet health in production?

## Automation & GitOps Questions

1. How would you implement automated canary analysis using Argo Rollouts to automatically promote or roll back based on error rate metrics?
2. What is the role of `kubectl rollout status` in a CI/CD pipeline, and how do you use it to gate deployments?

## Real-Time Production Issues

1. Your production Deployment has 10 replicas, and 7 of them are simultaneously crashing due to an OOMKilled error. The application team says no code changes were made. What is your investigation and remediation process?
2. A StatefulSet pod is stuck in `Terminating` state for 30 minutes, blocking a rolling update. What are the possible causes, and how do you safely force-delete the pod?
3. During peak traffic, your HPA is scaling pods faster than the cluster can provision them, causing a thundering herd problem. How do you redesign the autoscaling strategy to handle this gracefully?
