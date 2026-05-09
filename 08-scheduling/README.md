# Scheduling Interview Questions

## Core Concepts

1. How does the Kubernetes scheduler select a node for a pod, and what are the two main phases of the scheduling cycle?
2. What is the difference between a taint and a toleration, and how do they work together to control pod placement?
3. What are the three taint effects (`NoSchedule`, `PreferNoSchedule`, `NoExecute`), and how does each affect existing and new pods?
4. How does a `nodeSelector` differ from node affinity in terms of expressiveness and flexibility?
5. What is the difference between `requiredDuringSchedulingIgnoredDuringExecution` and `preferredDuringSchedulingIgnoredDuringExecution` in node affinity rules?
6. How does pod affinity differ from pod anti-affinity, and what are common production use cases for each?
7. What is a PriorityClass in Kubernetes, and how does it affect scheduling and pod preemption?
8. How does the Kubernetes preemption mechanism work when a high-priority pod cannot be scheduled due to resource constraints?
9. What are topology spread constraints, and how do they improve upon pod anti-affinity for distributing workloads across zones?
10. How does the `topologyKey` field in affinity and topology spread constraints work, and what are common values used in production?
11. What is the difference between a scheduler profile and a scheduler plugin, and how do you customize scheduling behavior?
12. How does the `schedulerName` field in a pod spec allow you to use a custom or secondary scheduler?
13. What is the role of the `DaemonSet` scheduler, and how does it differ from the default scheduler for placing DaemonSet pods?
14. How do resource requests influence scheduling decisions, and why is it important to set accurate requests rather than limits?
15. What is the `nodeName` field in a pod spec, and what are the implications of bypassing the scheduler by setting it directly?

## Intermediate Concepts

1. How do you configure a node to only accept pods from a specific team using taints and tolerations without affecting system DaemonSets?
2. What is the `InterPodAffinity` scheduling plugin, and what are the performance implications of using pod affinity in large clusters?
3. How do topology spread constraints handle the case where a new zone is added to the cluster with no existing pods?
4. What is the `minDomains` field in topology spread constraints, and how does it affect scheduling when fewer zones are available than expected?
5. How do you implement workload isolation between teams on shared nodes using a combination of taints, tolerations, and node affinity?
6. What is the `whenUnsatisfiable` field in topology spread constraints, and when would you use `DoNotSchedule` versus `ScheduleAnyway`?
7. How does the Kubernetes descheduler work, and what policies does it use to rebalance pods after cluster topology changes?
8. What is the `podTopologySpread` plugin, and how does it interact with pod affinity rules when both are configured on the same pod?
9. How do you configure a PriorityClass with `preemptionPolicy: Never`, and what use case does this serve?
10. What is the `schedulingGates` feature in Kubernetes, and how does it allow external controllers to delay pod scheduling?

## Advanced Concepts

1. How would you design a scheduling strategy for a cluster that hosts both latency-sensitive and batch workloads on the same nodes without interference?
2. What are the limitations of the default Kubernetes scheduler for ML/AI workloads that require GPU gang scheduling, and what alternatives exist?
3. How does the Kubernetes scheduler handle NUMA (Non-Uniform Memory Access) topology awareness for high-performance workloads?
4. What is the Coscheduling (Gang Scheduling) plugin, and how does it ensure all pods of a group are scheduled simultaneously?
5. How do you implement bin-packing versus spreading scheduling strategies, and when is each appropriate for cost optimization?

## Scenario-Based Questions

1. A critical pod is stuck in `Pending` state because no node satisfies its node affinity rules, but you can see nodes that appear to match. How do you diagnose the scheduling failure?
2. Your cluster has 3 availability zones, but all pods of a Deployment are being scheduled in a single zone despite topology spread constraints. What would you investigate?
3. A high-priority pod is preempting lower-priority pods during business hours, causing service disruptions. How do you redesign the priority class strategy to prevent this?
4. After adding new GPU nodes to the cluster, GPU workloads are still being scheduled on CPU-only nodes. What is the likely misconfiguration?
5. A team's pods are being evicted from nodes during resource pressure, but the team claims their pods should be protected. How do you verify and fix the QoS class and priority configuration?

## Troubleshooting Questions

1. A pod has a node affinity rule that should match several nodes, but the scheduler reports `0/10 nodes are available`. How do you decode the scheduler's filtering decision?
2. After adding a taint to a node, a DaemonSet pod is no longer running on it. How do you add the appropriate toleration to the DaemonSet without affecting other workloads?
3. Pods are being scheduled unevenly across nodes despite topology spread constraints. What are the common misconfigurations that cause uneven distribution?
4. A pod with `requiredDuringSchedulingIgnoredDuringExecution` node affinity is running on a node that no longer matches the affinity rule. Why is it still running, and how do you handle this?
5. The scheduler is taking unusually long to place pods in a large cluster. What metrics and logs would you examine to identify the scheduling bottleneck?

## Security Questions

1. How do you prevent untrusted workloads from being scheduled on control plane nodes using taints and RBAC restrictions?
2. What are the security implications of allowing users to set arbitrary `nodeSelector` values, and how do you restrict node selection using admission policies?
3. How do you ensure that sensitive workloads are only scheduled on nodes that have passed a specific compliance check or have a trusted hardware attestation?

## Monitoring & Observability Questions

1. What scheduler metrics would you monitor to detect scheduling latency and queue depth issues in a production cluster?
2. How do you identify pods that are frequently preempted and use this data to adjust priority class assignments?

## Automation & GitOps Questions

1. How do you manage PriorityClass resources as code and enforce their usage through admission policies in a GitOps workflow?
2. How would you automate the rebalancing of pods across nodes after a cluster scaling event using the Kubernetes descheduler?

## Real-Time Production Issues

1. During a cluster upgrade, half the nodes are cordoned simultaneously, causing hundreds of pods to be pending due to insufficient capacity. How do you manage the scheduling backlog and prioritize critical workloads?
2. A batch job with hundreds of pods is consuming all available scheduling capacity, starving out interactive workloads. How do you implement fair scheduling between batch and interactive workloads?
3. After a zone failure, the cluster autoscaler is adding new nodes in the remaining zones, but pods are not being scheduled on them due to stale affinity rules. What is your remediation plan?
