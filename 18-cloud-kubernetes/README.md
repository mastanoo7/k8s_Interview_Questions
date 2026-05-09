# Cloud Kubernetes Interview Questions

## Core Concepts

1. What are the key differences between Amazon EKS, Azure AKS, and Google GKE in terms of control plane management, pricing, and feature availability?
2. How does Amazon EKS manage the control plane, and what are the customer's responsibilities versus AWS's responsibilities in the shared responsibility model?
3. What is the difference between EKS managed node groups, self-managed node groups, and AWS Fargate profiles?
4. How does Azure AKS handle cluster upgrades, and what is the difference between automatic and manual upgrade channels?
5. What is GKE Autopilot, and how does it differ from GKE Standard in terms of node management and resource billing?
6. How do you configure IAM roles for service accounts (IRSA) in EKS to grant pods access to AWS services without static credentials?
7. What is Azure AD Workload Identity, and how does it replace pod-managed identities for AKS workloads?
8. How does GKE Workload Identity work, and how does it map Kubernetes service accounts to Google Cloud service accounts?
9. What is the EKS VPC CNI plugin, and how does it differ from other CNI plugins in terms of IP address management?
10. How do you configure cluster autoscaling in EKS, AKS, and GKE, and what are the cloud-specific considerations for each?
11. What is the difference between a public and private EKS cluster endpoint, and what are the security implications of each?
12. How do you implement multi-cluster management across cloud providers using tools like Anthos, Azure Arc, or Rancher?
13. What are the networking considerations for connecting an EKS cluster to on-premises infrastructure using VPN or Direct Connect?
14. How does GKE's Binary Authorization feature enforce image security policies at the cluster level?
15. What is the difference between EKS add-ons and self-managed cluster components, and how do you manage add-on lifecycle?

## Intermediate Concepts

1. How do you implement cross-account EKS cluster access using IAM roles and kubeconfig configuration?
2. What is the EKS Pod Identity feature, and how does it improve upon IRSA for pod-level AWS credential management?
3. How do you configure AKS with Azure CNI versus kubenet, and what are the trade-offs in terms of IP address consumption and network policy support?
4. What is GKE Dataplane V2, and how does it use eBPF to improve network policy enforcement and observability?
5. How do you implement node auto-provisioning in GKE, and how does it differ from the standard cluster autoscaler?
6. What are EKS Fargate limitations compared to EC2-based nodes, and what workload types are not suitable for Fargate?
7. How do you implement private cluster networking in AKS with private endpoints for the API server?
8. What is the Karpenter node provisioner, and how does it improve upon the Kubernetes cluster autoscaler for EKS?
9. How do you manage Kubernetes version upgrades in a managed service to minimize disruption to production workloads?
10. What are the cost optimization strategies for cloud-managed Kubernetes clusters, including spot/preemptible instances and right-sizing?

## Advanced Concepts

1. How would you design a multi-cloud Kubernetes architecture that provides workload portability and avoids vendor lock-in?
2. What are the operational challenges of running a hybrid Kubernetes environment with both cloud-managed and on-premises clusters?
3. How do you implement a global load balancing strategy for applications running across multiple cloud Kubernetes clusters?
4. What is the difference between cluster federation and multi-cluster service mesh for connecting workloads across cloud providers?
5. How do you implement disaster recovery for a cloud-managed Kubernetes cluster, including cross-region failover?

## Scenario-Based Questions

1. Your EKS cluster is experiencing node scaling delays during traffic spikes because the cluster autoscaler is too slow. How do you implement Karpenter to improve scaling responsiveness?
2. An AKS cluster upgrade has failed midway, leaving some node pools on the old version and others on the new version. How do you assess the situation and complete the upgrade safely?
3. You need to migrate a self-managed Kubernetes cluster to GKE with zero downtime. Walk through your migration strategy, including data migration and traffic cutover.
4. Your EKS cluster's pods are being throttled by AWS API rate limits when using IRSA. How do you diagnose and resolve the rate limiting issue?
5. A GKE cluster is consuming significantly more resources than expected due to system overhead. How do you identify the overhead sources and optimize cluster efficiency?

## Troubleshooting Questions

1. EKS worker nodes are failing to join the cluster after being launched by the autoscaler. What are the most common causes, and how do you diagnose them?
2. AKS pods are unable to pull images from Azure Container Registry despite the cluster having the correct managed identity permissions. What would you investigate?
3. GKE nodes are being preempted during business hours, causing service disruptions. How do you configure the cluster to minimize preemption impact?
4. An EKS cluster's API server is returning intermittent 504 errors. How do you diagnose whether the issue is in the EKS control plane or the VPC networking?
5. After enabling private cluster mode in AKS, `kubectl` commands from the CI/CD pipeline are failing. How do you configure secure access to the private API server?

## Security Questions

1. How do you implement a security baseline for an EKS cluster that meets CIS EKS Benchmark requirements?
2. What are the security risks of using the default `aws-auth` ConfigMap for EKS access management, and how does EKS access entries improve this?
3. How do you implement network isolation for a multi-tenant AKS cluster where different customers' workloads must be completely isolated?

## Monitoring & Observability Questions

1. How do you implement centralized monitoring for multiple EKS clusters using Amazon Managed Prometheus and Grafana?
2. What GKE-specific metrics and logs would you monitor to detect cluster health issues before they impact production workloads?

## Automation & GitOps Questions

1. How do you automate EKS cluster provisioning using Terraform with all required add-ons, IAM roles, and security configurations?
2. How would you implement a GitOps workflow that manages both the AKS cluster infrastructure (via Terraform) and the application deployments (via Argo CD) from the same repository?

## Real-Time Production Issues

1. An EKS cluster in a critical region is experiencing a control plane outage due to an AWS service disruption. How do you manage the incident and communicate with stakeholders while the cluster is unavailable?
2. A GKE cluster has been accidentally deleted by a team member with excessive IAM permissions. How do you recover the cluster and its workloads, and how do you prevent this from happening again?
3. Your AKS cluster is hitting Azure subscription-level resource quotas, preventing new nodes from being provisioned during a traffic spike. How do you respond to the immediate capacity crisis and implement long-term quota management?
