# Kubernetes Operations Interview Questions

## Core Concepts

1. What is a rolling update in Kubernetes, and how do `maxSurge` and `maxUnavailable` parameters control the update behavior?
2. How do you perform a rollback of a Deployment, and what information does Kubernetes retain about previous revisions?
3. What is the difference between a canary deployment and a blue-green deployment, and what are the operational trade-offs of each?
4. How does a Pod Disruption Budget (PDB) protect application availability during voluntary disruptions like node drains or cluster upgrades?
5. What is the difference between a voluntary and involuntary disruption in Kubernetes, and how does PDB apply to each?
6. How do you implement a blue-green deployment in Kubernetes using Services and label selectors without a service mesh?
7. What is the `kubectl rollout` command family, and how do you use it to monitor, pause, resume, and undo deployments?
8. How does Kubernetes handle the `revisionHistoryLimit` field in a Deployment, and what is the operational impact of setting it too low?
9. What is a maintenance window in Kubernetes operations, and how do you implement one with minimal impact on running workloads?
10. How do you implement high availability for the Kubernetes control plane, and what is the minimum node count for a production HA setup?
11. What is the difference between cluster-level HA and application-level HA in Kubernetes?
12. How do you implement disaster recovery for a Kubernetes cluster, and what components need to be backed up?
13. What is multi-cluster management, and what tools are available for managing workloads across multiple Kubernetes clusters?
14. How does the `kubectl patch` command work, and when would you use strategic merge patch versus JSON merge patch?
15. What is a Kubernetes operator, and how does it extend Kubernetes to manage complex stateful applications?

## Intermediate Concepts

1. How do you implement a canary deployment using Argo Rollouts with automated analysis and promotion criteria?
2. What is the process for performing a zero-downtime database schema migration in a Kubernetes environment?
3. How do you configure a PDB to allow cluster autoscaler to scale down nodes while protecting application availability?
4. What is the difference between `kubectl apply --server-side` and `kubectl apply --client-side`, and which is preferred for GitOps workflows?
5. How do you implement multi-cluster failover for a stateless application using DNS-based traffic routing?
6. What is the `kubectl wait` command, and how do you use it in automation scripts to gate on resource conditions?
7. How do you manage Kubernetes operator upgrades without disrupting the managed applications?
8. What is the difference between active-active and active-passive multi-cluster architectures, and when is each appropriate?
9. How do you implement a feature flag system for Kubernetes deployments to enable gradual rollouts without code changes?
10. What is the role of `kubectl annotate` in triggering rolling restarts, and how does `kubectl rollout restart` work internally?

## Advanced Concepts

1. How would you design a multi-region Kubernetes deployment with automatic failover, data replication, and traffic management?
2. What are the operational challenges of running stateful applications across multiple Kubernetes clusters, and how do you address data consistency?
3. How do you implement progressive delivery with automated rollback based on SLO breach detection?
4. What is the GitOps operator pattern, and how does it differ from push-based CI/CD in terms of operational security and auditability?
5. How do you implement chaos engineering practices in a production Kubernetes environment to validate resilience?

## Scenario-Based Questions

1. You need to deploy a breaking API change to a production service that has 50 downstream consumers. How do you design a deployment strategy that allows gradual migration without breaking existing consumers?
2. A production Deployment needs to be rolled back, but the previous revision had a critical security vulnerability. How do you roll back to a specific safe revision while skipping the vulnerable one?
3. Your cluster needs to undergo a major infrastructure migration (e.g., moving from one cloud region to another). How do you plan and execute this with zero downtime for production workloads?
4. A PDB is blocking a node drain during a critical security patch. The application team is unavailable. What are your options, and how do you decide whether to override the PDB?
5. You need to implement a canary deployment for a stateful service that uses a database. How do you handle the database schema compatibility between the canary and stable versions?

## Troubleshooting Questions

1. A rolling update is progressing but has been stuck at 50% for 20 minutes. The new pods are running but not passing readiness checks. How do you diagnose and decide whether to continue or roll back?
2. After a rollback, the application is still showing errors. Investigation reveals the rollback went to the wrong revision. How do you identify the correct revision and execute a targeted rollback?
3. A PDB is configured with `minAvailable: 100%`, which is blocking all maintenance operations. How do you safely modify the PDB without causing a service outage?
4. After a blue-green deployment switch, some users are still hitting the old (green) version. How do you diagnose the traffic routing issue?
5. A Kubernetes operator is stuck in a reconciliation loop after an upgrade, repeatedly updating a resource. How do you diagnose and break the loop?

## Security Questions

1. How do you implement deployment approval gates in a production Kubernetes environment to require human approval before promoting to production?
2. What are the security implications of using `kubectl patch` to modify running workloads outside of the GitOps workflow, and how do you detect and prevent this?
3. How do you implement immutable deployments where pods cannot be modified after creation, only replaced?

## Monitoring & Observability Questions

1. What metrics and dashboards would you create to monitor the health and progress of a rolling deployment in real time?
2. How do you implement deployment frequency, lead time, and change failure rate tracking for Kubernetes deployments as DORA metrics?

## Automation & GitOps Questions

1. How do you implement automated rollback triggered by Prometheus alerts using Argo Rollouts or a custom controller?
2. How would you design a multi-stage promotion pipeline (dev → staging → production) with automated testing gates between each stage?

## Real-Time Production Issues

1. A production deployment is causing a cascading failure across dependent services. The deployment is 70% complete. Do you continue, pause, or roll back, and how do you make this decision under pressure?
2. During a planned maintenance window, a node drain is taking much longer than expected due to a pod with a PDB that cannot be evicted. The maintenance window is closing. What are your options?
3. A multi-cluster failover was triggered automatically, but the secondary cluster is not handling the full production load. How do you diagnose the capacity issue and manage the incident?
