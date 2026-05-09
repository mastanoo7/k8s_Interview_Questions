# GitOps & Continuous Delivery Interview Questions

## Core Concepts

1. What is GitOps, and how does it differ from traditional push-based CI/CD deployment models?
2. What are the four core principles of GitOps as defined by the OpenGitOps specification?
3. How does Argo CD implement the GitOps reconciliation loop, and what is the role of the Application controller?
4. What is the difference between Argo CD and FluxCD in terms of architecture, multi-tenancy support, and operational model?
5. How does Argo CD handle drift detection, and what happens when the live cluster state diverges from the Git repository?
6. What is an Argo CD `Application` resource, and what are the key fields that define the source, destination, and sync policy?
7. How does FluxCD's source controller work, and what source types does it support beyond Git repositories?
8. What is an Argo CD `ApplicationSet`, and how does it enable templated multi-cluster or multi-environment deployments?
9. How does Argo CD handle Helm chart deployments differently from raw Kubernetes manifests?
10. What is the difference between `auto-sync` and `manual sync` in Argo CD, and when is each appropriate for production?
11. How does FluxCD's Kustomization controller differ from the HelmRelease controller in terms of reconciliation behavior?
12. What is drift detection in GitOps, and how do you configure alerts when drift is detected in a production cluster?
13. How do you manage secrets in a GitOps workflow without storing sensitive values in Git?
14. What is the `sync wave` feature in Argo CD, and how does it control the order of resource deployment?
15. How does Argo CD's `resource health` assessment work, and how do you define custom health checks for CRDs?

## Intermediate Concepts

1. How do you implement multi-cluster GitOps with Argo CD, managing hundreds of clusters from a central control plane?
2. What is the Argo CD `App of Apps` pattern, and how does it enable hierarchical application management?
3. How do you implement environment promotion in a GitOps workflow without duplicating configuration across branches?
4. What is FluxCD's image automation controller, and how does it automate image tag updates in Git repositories?
5. How do you implement RBAC in Argo CD to restrict which teams can deploy to which clusters and namespaces?
6. What is the difference between Argo CD's `Replace` and `Apply` sync options, and when would you use `Replace`?
7. How do you handle CRD management in a GitOps workflow, particularly when CRDs need to be installed before the applications that use them?
8. What is the `ignoreDifferences` field in an Argo CD Application, and when would you use it to suppress false drift alerts?
9. How do you implement GitOps for cluster-level resources (namespaces, ClusterRoles) that require elevated permissions?
10. What is the Argo CD `sync window` feature, and how does it implement deployment freeze periods?

## Advanced Concepts

1. How would you design a GitOps platform for 50 teams with different deployment frequencies, approval requirements, and target environments?
2. What are the security implications of the GitOps pull model compared to push-based deployments, and how do you secure the GitOps operator's cluster access?
3. How do you implement progressive delivery in a GitOps workflow using Argo Rollouts integrated with Argo CD?
4. What is the challenge of managing stateful application configuration in GitOps, and how do you handle database migrations declaratively?
5. How do you implement GitOps for multi-cloud deployments where different clusters have different capabilities and configurations?

## Scenario-Based Questions

1. A developer has made a direct `kubectl apply` change to a production resource managed by Argo CD. The change is causing issues. How do you identify the drift, revert to the Git state, and prevent direct cluster modifications in the future?
2. An Argo CD sync is failing because a Helm chart dependency is unavailable from the chart repository. How do you diagnose the issue and implement a fallback strategy?
3. You need to implement a GitOps workflow for a new team that requires approval gates before production deployments. How do you configure Argo CD sync policies and integrate with a change management system?
4. A FluxCD reconciliation is creating a reconciliation loop where each sync triggers a change that triggers another sync. How do you identify and break the loop?
5. Your GitOps repository has grown to 10,000 files across 200 applications, and Argo CD is experiencing performance issues. How do you restructure the repository and Argo CD configuration for better scalability?

## Troubleshooting Questions

1. An Argo CD Application is in `OutOfSync` state, but `kubectl diff` shows no differences. What are the possible causes of false drift detection?
2. A FluxCD HelmRelease is stuck in `Reconciling` state for 30 minutes. How do you diagnose the issue?
3. Argo CD is not detecting changes pushed to the Git repository. The webhook is configured but not triggering syncs. What would you investigate?
4. After an Argo CD upgrade, several Applications are showing `Unknown` health status for resources that were previously healthy. What is the likely cause?
5. A GitOps sync is partially applying resources and failing on specific resources due to webhook validation errors. How do you identify which resources are failing and why?

## Security Questions

1. How do you implement least-privilege access for Argo CD's cluster credentials, ensuring it can only manage resources in specific namespaces?
2. What are the security risks of storing Helm values files with environment-specific configurations in a public Git repository?
3. How do you implement signed commits as a requirement for GitOps deployments to prevent unauthorized changes?

## Monitoring & Observability Questions

1. What Argo CD metrics would you monitor to detect sync failures, reconciliation latency, and application health degradation?
2. How do you implement alerting for GitOps drift events to notify teams when production state diverges from the desired state in Git?

## Automation & GitOps Questions

1. How do you automate the creation of Argo CD Applications for new microservices using ApplicationSets and a Git directory generator?
2. How would you implement automated environment promotion using FluxCD's image automation and pull request-based approval workflows?

## Real-Time Production Issues

1. Argo CD is continuously syncing a production application, causing repeated pod restarts. The Git repository has not changed. What is causing the continuous sync, and how do you stop it?
2. A GitOps repository merge has accidentally deleted 10 Application manifests, causing Argo CD to delete the corresponding production workloads. How do you recover and implement safeguards against accidental deletions?
3. Your GitOps control plane (Argo CD) is itself experiencing an outage. How do you manage emergency deployments while the GitOps system is unavailable, and how do you reconcile changes after recovery?
