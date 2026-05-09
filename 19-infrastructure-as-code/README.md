# Infrastructure as Code Interview Questions

## Core Concepts

1. What is Infrastructure as Code (IaC), and how does it apply to Kubernetes cluster provisioning and management?
2. How does Terraform manage Kubernetes cluster lifecycle, and what are the key Terraform providers for EKS, AKS, and GKE?
3. What is the difference between Terraform's declarative approach and Ansible's procedural approach for Kubernetes infrastructure management?
4. How do you manage Terraform state for Kubernetes cluster infrastructure in a team environment with multiple contributors?
5. What is the Terraform Kubernetes provider, and how does it differ from using `kubectl` or Helm for managing Kubernetes resources?
6. How do you implement Terraform modules for reusable Kubernetes cluster configurations across multiple environments?
7. What is Ansible's role in Kubernetes cluster management, and how does it complement Terraform for post-provisioning configuration?
8. How do you implement idempotent Kubernetes cluster provisioning using Terraform to ensure consistent results on repeated runs?
9. What is Cluster API (CAPI), and how does it enable declarative Kubernetes cluster lifecycle management using Kubernetes itself?
10. How do you manage Terraform provider version constraints for Kubernetes infrastructure to prevent breaking changes?
11. What is the difference between `terraform plan` and `terraform apply` in the context of Kubernetes cluster changes, and how do you use plan output for change review?
12. How do you implement Terraform workspaces for managing multiple Kubernetes cluster environments (dev, staging, prod)?
13. What is the Pulumi IaC tool, and how does it differ from Terraform for Kubernetes infrastructure management?
14. How do you implement drift detection for Kubernetes infrastructure managed by Terraform?
15. What is the role of Ansible playbooks in Kubernetes node configuration, and how do you use them for post-bootstrap node hardening?

## Intermediate Concepts

1. How do you implement a Terraform pipeline that provisions a Kubernetes cluster, installs core add-ons, and deploys initial workloads in a single automated workflow?
2. What are the challenges of managing Kubernetes CRDs with Terraform, and how do you handle CRD installation ordering?
3. How do you implement Terraform remote state locking to prevent concurrent modifications to Kubernetes infrastructure?
4. What is the `terraform import` command, and how do you use it to bring existing Kubernetes infrastructure under Terraform management?
5. How do you implement Ansible dynamic inventory for Kubernetes nodes in a cloud environment where node IPs change frequently?
6. What is the difference between Terraform `null_resource` and `local-exec` provisioners for running `kubectl` commands after cluster creation?
7. How do you implement secret management for Terraform configurations that provision Kubernetes clusters with sensitive parameters?
8. What is the Crossplane project, and how does it enable infrastructure provisioning using Kubernetes-native APIs?
9. How do you implement Terraform testing using `terratest` for Kubernetes infrastructure modules?
10. What is the difference between managing Kubernetes namespaces and RBAC with Terraform versus GitOps tools like Argo CD?

## Advanced Concepts

1. How would you design a self-service Kubernetes cluster provisioning platform using Terraform, Cluster API, and a developer portal?
2. What are the operational challenges of managing 50+ Kubernetes clusters with Terraform, and how do you implement a scalable IaC strategy?
3. How do you implement GitOps for Terraform-managed Kubernetes infrastructure using Atlantis or Terraform Cloud?
4. What is the difference between immutable infrastructure (replace nodes) and mutable infrastructure (patch nodes) for Kubernetes, and when is each appropriate?
5. How do you implement automated compliance checking for Terraform Kubernetes configurations using tools like Checkov or tfsec?

## Scenario-Based Questions

1. A Terraform apply has partially failed while provisioning an EKS cluster, leaving the infrastructure in an inconsistent state. How do you diagnose and recover without destroying and recreating everything?
2. You need to migrate Kubernetes cluster infrastructure from manually created resources to Terraform management without disrupting running workloads. How do you execute this migration?
3. A Terraform module used by 20 teams to provision Kubernetes clusters has a breaking change. How do you manage the module versioning and coordinate the upgrade across all teams?
4. Your Terraform state file for a production Kubernetes cluster has been accidentally deleted. How do you recover the state without destroying the cluster?
5. You need to implement a multi-cloud Kubernetes provisioning strategy using Terraform that works consistently across AWS, Azure, and GCP. How do you design the module structure?

## Troubleshooting Questions

1. Terraform is reporting that a Kubernetes resource needs to be replaced on every `plan` even though no changes were made. What causes this, and how do you resolve it?
2. An Ansible playbook for Kubernetes node configuration is failing on some nodes but not others. How do you implement idempotency checks and error handling?
3. Terraform is timing out when waiting for an EKS cluster to become active. What are the common causes, and how do you configure appropriate timeouts?
4. After a Terraform upgrade, the Kubernetes provider is behaving differently and creating duplicate resources. How do you diagnose and resolve provider version incompatibilities?
5. A Cluster API cluster is stuck in provisioning state. How do you diagnose the issue using Cluster API's own Kubernetes resources?

## Security Questions

1. How do you implement least-privilege IAM roles for Terraform to provision Kubernetes clusters without granting excessive cloud permissions?
2. What are the security risks of storing Kubernetes cluster credentials in Terraform state, and how do you mitigate them?
3. How do you implement policy-as-code for Terraform Kubernetes configurations using Sentinel or OPA to enforce security standards?

## Monitoring & Observability Questions

1. How do you implement monitoring for Terraform-managed Kubernetes infrastructure to detect configuration drift between the desired state and actual state?
2. What metrics would you track for a Kubernetes cluster provisioning pipeline to measure provisioning time, success rate, and failure patterns?

## Automation & GitOps Questions

1. How do you implement a GitOps workflow for Kubernetes infrastructure using Terraform and Atlantis, where pull requests trigger plan and merge triggers apply?
2. How would you automate the full lifecycle of a Kubernetes cluster (create, upgrade, scale, delete) using Cluster API and GitOps principles?

## Real-Time Production Issues

1. A Terraform apply is running in CI/CD and has been executing for 2 hours without completing. The Kubernetes cluster appears healthy. How do you safely interrupt and recover the Terraform operation?
2. A misconfigured Terraform module has been applied to 10 production Kubernetes clusters, changing security group rules and breaking network connectivity. How do you execute a coordinated rollback?
3. Your IaC pipeline has provisioned a Kubernetes cluster with incorrect node sizes, causing performance issues. How do you resize the node groups without disrupting running workloads?
