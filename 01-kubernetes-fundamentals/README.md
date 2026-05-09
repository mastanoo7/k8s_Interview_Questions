# Kubernetes Fundamentals Interview Questions

## Core Concepts

1. What are the primary responsibilities of the Kubernetes control plane, and how do its components interact during a pod scheduling event?
2. How does the Kubernetes API server handle authentication, authorization, and admission control for incoming requests?
3. What is the role of the `etcd` datastore in a Kubernetes cluster, and what data does it persist?
4. Explain the difference between a Kubernetes object's `spec` and `status` fields and how the reconciliation loop uses them.
5. What is the Kubernetes watch mechanism, and how do controllers use it to react to cluster state changes?
6. How does `kubectl` communicate with the Kubernetes API server, and what is the role of the kubeconfig file?
7. What is the purpose of the `kube-proxy` component, and how does it implement service networking on each node?
8. Describe the function of the `kubelet` and how it ensures the desired state of pods on a worker node.
9. What is a Kubernetes namespace, and how does it provide resource isolation within a cluster?
10. How do labels and selectors work together in Kubernetes, and what is the difference between equality-based and set-based selectors?
11. What is the difference between labels and annotations in Kubernetes, and when would you use each?
12. How does the Kubernetes API versioning system work, and what is the significance of `alpha`, `beta`, and `stable` API groups?
13. What is a Kubernetes controller, and how does the controller manager coordinate multiple controllers?
14. Explain the concept of a Kubernetes finalizer and how it affects object deletion.
15. What is the difference between imperative and declarative Kubernetes management, and when is each approach appropriate in production?

## Intermediate Concepts

1. How does the Kubernetes garbage collector work, and what is the difference between foreground and background cascading deletion?
2. What is the role of the `cloud-controller-manager`, and how does it differ from the `kube-controller-manager`?
3. How does Kubernetes handle API request throttling, and what are the implications for large-scale automation?
4. What is a Custom Resource Definition (CRD), and how does it extend the Kubernetes API?
5. How does the Kubernetes scheduler's filtering and scoring phases determine pod placement?
6. What is the significance of the `resourceVersion` field in Kubernetes objects, and how is it used for optimistic concurrency?
7. How do Kubernetes owner references work, and what role do they play in garbage collection?
8. What is the difference between a `ClusterRole` and a `Role` in Kubernetes RBAC?
9. How does the `kubectl apply` command differ from `kubectl create` and `kubectl replace` in terms of server-side vs. client-side apply?
10. What is the Kubernetes admission webhook mechanism, and what is the difference between mutating and validating webhooks?

## Advanced Concepts

1. How does server-side apply differ from client-side apply, and what are the implications for managing field ownership in GitOps workflows?
2. What is the Kubernetes aggregation layer, and how does it allow extending the API server with custom API groups?
3. How does the Kubernetes scheduler handle gang scheduling, and what are the limitations of the default scheduler for batch workloads?
4. What is the difference between a static pod and a regular pod, and in what scenarios are static pods used in production clusters?
5. How does the Kubernetes API server handle leader election in a highly available control plane setup?

## Scenario-Based Questions

1. Your team is migrating a monolithic application to Kubernetes. The application requires specific environment variables, shared storage between components, and a sidecar for log shipping. How would you design the Kubernetes object model for this application?
2. A developer reports that `kubectl apply` is overwriting changes made by another team member. How would you investigate and resolve field ownership conflicts using server-side apply?
3. You need to extend Kubernetes to support a custom resource type for your internal platform. Walk through the process of designing and deploying a CRD with validation and a custom controller.
4. Your cluster has multiple teams sharing the same namespace, causing resource conflicts. How would you redesign the namespace strategy and enforce isolation?
5. After a cluster upgrade, several controllers stop functioning correctly. How would you diagnose whether the issue is related to API version deprecations?

## Troubleshooting Questions

1. A `kubectl get pods` command returns no output even though pods are expected to be running. What are the first steps you would take to diagnose this?
2. The Kubernetes API server is returning `503 Service Unavailable` errors intermittently. How would you systematically investigate the root cause?
3. A CRD-based resource is stuck in a terminating state indefinitely. What is the likely cause, and how would you resolve it?
4. After applying a YAML manifest, the object is created but immediately deleted. What Kubernetes mechanisms could cause this behavior?
5. `kubectl describe node` shows a node in `NotReady` state. Walk through your diagnostic process to identify and resolve the issue.

## Security Questions

1. How would you restrict `kubectl exec` access to production pods while allowing it in development namespaces?
2. What are the security implications of using `kubectl proxy`, and how would you mitigate them in a production environment?
3. How does Kubernetes handle kubeconfig file security, and what are the risks of storing cluster credentials in CI/CD pipelines?

## Monitoring & Observability Questions

1. How would you monitor Kubernetes API server request latency and error rates using Prometheus metrics?
2. What Kubernetes events should you alert on to proactively detect cluster health degradation?

## Automation & GitOps Questions

1. How would you automate the validation of Kubernetes YAML manifests in a CI pipeline before they are applied to a cluster?
2. What is the role of `kubectl diff` in a GitOps workflow, and how does it help prevent unintended changes?

## Real-Time Production Issues

1. Your production cluster's API server is experiencing high latency during peak hours. The `etcd` cluster shows increased write latency. What steps would you take to diagnose and resolve this?
2. A namespace deletion is stuck in `Terminating` state for over an hour. What are the possible causes, and how would you force-complete the deletion safely?
3. After a node replacement, several pods that were running on the old node are not being rescheduled. What would you investigate to determine why the scheduler is not placing them on available nodes?
