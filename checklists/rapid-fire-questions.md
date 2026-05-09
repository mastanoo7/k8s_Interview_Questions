# Kubernetes Rapid-Fire Interview Questions

> Quick-fire questions for last-minute interview preparation. These cover fundamental concepts that every Kubernetes professional should answer instantly.

---

## ⚡ Architecture & Components

1. What port does the Kubernetes API server listen on by default?
2. Which component is responsible for scheduling pods onto nodes?
3. What is the default etcd port?
4. Which component runs on every worker node and manages pod lifecycle?
5. What is the role of `kube-proxy` on each node?
6. What is the difference between a static pod and a regular pod?
7. Where are static pod manifests stored by default?
8. What is the default namespace for Kubernetes system components?
9. What command shows the version of all cluster components?
10. What is the minimum number of etcd nodes required for quorum in a 3-node cluster?

---

## ⚡ Pods & Workloads

11. What is the default restart policy for a pod?
12. What exit code indicates an OOMKilled container?
13. What is the difference between `Pending` and `ContainerCreating` pod phases?
14. How many containers can a pod have?
15. What is the purpose of an init container?
16. What is the difference between `RollingUpdate` and `Recreate` deployment strategies?
17. What field controls how many old ReplicaSets a Deployment retains?
18. What is the default `revisionHistoryLimit` for a Deployment?
19. What is the difference between a Job and a CronJob?
20. What does `completionMode: Indexed` do for a Kubernetes Job?
21. What is the purpose of `terminationGracePeriodSeconds`?
22. What is the default value of `terminationGracePeriodSeconds`?
23. What is a DaemonSet used for?
24. What happens to a DaemonSet pod when a new node is added to the cluster?
25. What is the difference between HPA and VPA?

---

## ⚡ Networking

26. What is the default Kubernetes DNS domain?
27. What is the FQDN format for a service in Kubernetes?
28. What is the difference between ClusterIP and NodePort services?
29. What port range is used for NodePort services by default?
30. What is a headless service?
31. What does `clusterIP: None` do in a service spec?
32. What is the difference between `Ingress` and a `Service`?
33. What CNI plugin does NOT support NetworkPolicy by default?
34. What is the default behavior when no NetworkPolicy is applied to a pod?
35. What does `externalTrafficPolicy: Local` do?
36. What is the purpose of `EndpointSlices`?
37. What is CoreDNS?
38. What is the default DNS policy for a pod?

---

## ⚡ Storage

39. What are the three PersistentVolume access modes?
40. What does `ReclaimPolicy: Retain` do when a PVC is deleted?
41. What is the difference between static and dynamic PV provisioning?
42. What is a StorageClass?
43. What is the `WaitForFirstConsumer` volume binding mode used for?
44. What is a VolumeSnapshot?
45. What is the CSI?
46. What happens to a PV when its bound PVC is deleted with `ReclaimPolicy: Delete`?
47. What is `subPath` used for in a volume mount?
48. What is the `ReadWriteOncePod` access mode?

---

## ⚡ Security

49. What is RBAC?
50. What is the difference between a Role and a ClusterRole?
51. What is the difference between a RoleBinding and a ClusterRoleBinding?
52. What is a ServiceAccount?
53. What does `automountServiceAccountToken: false` do?
54. What are the three Pod Security Standard levels?
55. What is an admission controller?
56. What is the difference between a mutating and validating webhook?
57. What does `allowPrivilegeEscalation: false` prevent?
58. What is a seccomp profile?
59. What is the purpose of `readOnlyRootFilesystem: true`?
60. How are Kubernetes Secrets stored in etcd by default?

---

## ⚡ Scheduling

61. What is a taint?
62. What is a toleration?
63. What are the three taint effects?
64. What is the difference between `nodeSelector` and node affinity?
65. What is `requiredDuringSchedulingIgnoredDuringExecution`?
66. What is a PriorityClass?
67. What happens when a high-priority pod cannot be scheduled?
68. What is a topology spread constraint?
69. What is the `topologyKey` field used for?
70. What does `kubectl cordon` do?

---

## ⚡ Configuration

71. What is the difference between a ConfigMap and a Secret?
72. How are Secrets encoded in Kubernetes?
73. What is the Downward API?
74. What is the difference between `resources.requests` and `resources.limits`?
75. What are the three Kubernetes QoS classes?
76. What is a ResourceQuota?
77. What is a LimitRange?
78. What is an immutable ConfigMap?
79. What is the `projected` volume type?
80. What happens when a container exceeds its CPU limit versus its memory limit?

---

## ⚡ Operations & Troubleshooting

81. What command shows the logs of a previously crashed container?
82. What command drains a node for maintenance?
83. What command rolls back a deployment to the previous version?
84. What command shows the rollout history of a deployment?
85. What is `kubectl diff` used for?
86. What is an ephemeral container?
87. What does `kubectl debug` do?
88. What command checks RBAC permissions for a user?
89. What is a PodDisruptionBudget?
90. What does `kubectl apply --server-side` do differently from client-side apply?

---

## ⚡ Helm & GitOps

91. What is Helm?
92. What is the difference between `helm install` and `helm upgrade --install`?
93. Where does Helm store release state in Kubernetes?
94. What is a Helm hook?
95. What is Kustomize?
96. What is GitOps?
97. What is the difference between Argo CD and FluxCD?
98. What is drift detection in GitOps?
99. What is an Argo CD ApplicationSet?
100. What is the `sync wave` feature in Argo CD?

---

## ⚡ Observability

101. What is the difference between Metrics Server and Prometheus?
102. What is `kube-state-metrics`?
103. What is the difference between Fluentd and Fluent Bit?
104. What is Loki?
105. What are the four golden signals of monitoring?
106. What is an SLI?
107. What is an SLO?
108. What is an error budget?
109. What is distributed tracing?
110. What is OpenTelemetry?

---

## ⚡ Cloud & Advanced

111. What is IRSA in EKS?
112. What is Workload Identity in GKE?
113. What is Karpenter?
114. What is the difference between EKS managed node groups and Fargate?
115. What is Cluster API?
116. What is a service mesh?
117. What is mTLS?
118. What is Istio's `VirtualService`?
119. What is Falco?
120. What is `kube-bench`?

---

> **Tip:** Practice answering each question in under 30 seconds. If you hesitate on any question, add that topic to your study list.
