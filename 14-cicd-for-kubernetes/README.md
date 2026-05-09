# CI/CD for Kubernetes Interview Questions

## Core Concepts

1. What are the key differences between a push-based and pull-based CI/CD model for Kubernetes deployments?
2. How do you design a CI/CD pipeline that builds a container image, scans it for vulnerabilities, and deploys it to Kubernetes?
3. What is the role of a container registry in a Kubernetes CI/CD pipeline, and how do you manage image tagging strategies?
4. How does GitHub Actions integrate with Kubernetes for automated deployments, and what authentication methods are available?
5. What is Tekton, and how does it differ from Jenkins and GitHub Actions as a Kubernetes-native CI/CD solution?
6. How do you implement environment promotion (dev → staging → production) in a CI/CD pipeline with appropriate approval gates?
7. What is Argo Workflows, and how does it enable complex DAG-based pipeline execution on Kubernetes?
8. How do you manage CI/CD pipeline credentials for Kubernetes cluster access without storing long-lived tokens?
9. What is the difference between a CI pipeline and a CD pipeline in the context of Kubernetes deployments?
10. How do you implement image immutability in a CI/CD pipeline to ensure that deployed images are never overwritten?
11. What is a deployment pipeline gate, and how do you implement automated quality gates based on test results and security scans?
12. How does GitLab CI/CD integrate with Kubernetes using the GitLab Agent for Kubernetes (KAS)?
13. What is the role of a `Dockerfile` versus a `Containerfile` in a Kubernetes CI/CD pipeline?
14. How do you implement multi-architecture (amd64/arm64) image builds in a CI/CD pipeline for Kubernetes?
15. What is the difference between `docker build` and `kaniko` for building container images in a Kubernetes CI/CD pipeline?

## Intermediate Concepts

1. How do you implement a CI/CD pipeline that automatically updates Kubernetes manifests in a GitOps repository after a successful build?
2. What is the `DORA` metrics framework, and how do you instrument a Kubernetes CI/CD pipeline to measure deployment frequency and lead time?
3. How do you implement parallel test execution in a Tekton pipeline to reduce overall pipeline duration?
4. What is the difference between `buildah`, `kaniko`, and `ko` for building container images in a rootless, daemonless CI environment?
5. How do you implement pipeline-as-code for a Jenkins-based Kubernetes deployment pipeline using a `Jenkinsfile`?
6. What is the role of a `values.yaml` override file in a CI/CD pipeline that deploys Helm charts to multiple environments?
7. How do you implement automated rollback in a CI/CD pipeline when a deployment health check fails after promotion?
8. What is the GitHub Actions `OIDC` token mechanism, and how does it enable keyless authentication to cloud providers from CI pipelines?
9. How do you implement a CI/CD pipeline that validates Kubernetes manifests using `kubeval`, `kube-score`, or `conftest` before deployment?
10. What is the difference between a `ClusterIP` service and a `LoadBalancer` service in the context of CI/CD pipeline integration testing?

## Advanced Concepts

1. How would you design a CI/CD platform for 200 microservices with independent release cycles, shared infrastructure, and different deployment strategies?
2. What are the security challenges of running CI/CD pipelines inside a Kubernetes cluster, and how do you isolate pipeline workloads from production?
3. How do you implement supply chain security in a CI/CD pipeline using SLSA (Supply-chain Levels for Software Artifacts) framework?
4. What is the Tekton Chains project, and how does it implement automated artifact signing and provenance generation?
5. How do you implement a feature branch deployment strategy where each pull request gets its own isolated Kubernetes namespace?

## Scenario-Based Questions

1. Your CI/CD pipeline is deploying to production 50 times per day, and a bad deployment slipped through automated tests. How do you implement additional safeguards without significantly slowing down the pipeline?
2. A CI/CD pipeline is failing intermittently due to flaky integration tests that run against a shared Kubernetes cluster. How do you redesign the testing strategy to eliminate flakiness?
3. You need to implement a CI/CD pipeline for a monorepo with 30 services where only changed services should be built and deployed. How do you implement selective builds and deployments?
4. A security scan in the CI pipeline is blocking all deployments due to a critical CVE in a base image that has no available fix. How do you manage this situation?
5. Your CI/CD pipeline takes 45 minutes end-to-end. The team wants it reduced to under 10 minutes. How do you analyze and optimize the pipeline?

## Troubleshooting Questions

1. A GitHub Actions workflow is failing to authenticate to a Kubernetes cluster in a CI environment. What are the common authentication issues and how do you resolve them?
2. A Tekton pipeline is stuck with a `TaskRun` in `Running` state for 2 hours. How do you diagnose whether it is a pipeline logic issue or a resource constraint?
3. A CI/CD pipeline is successfully deploying to staging but failing in production with a different error. Both environments use the same manifests. What environmental differences would you investigate?
4. Container image builds in the CI pipeline are taking 20 minutes due to large layer sizes. How do you optimize the Dockerfile and build cache strategy?
5. A deployment pipeline is creating duplicate resources because the pipeline ran twice simultaneously. How do you implement idempotency in the deployment process?

## Security Questions

1. How do you implement least-privilege CI/CD service accounts that can only deploy to specific namespaces in a Kubernetes cluster?
2. What are the risks of using `docker:dind` (Docker-in-Docker) in a Kubernetes CI/CD pipeline, and what are the secure alternatives?
3. How do you implement image provenance verification in a CD pipeline to ensure only images built by your CI system are deployed to production?

## Monitoring & Observability Questions

1. How do you implement pipeline observability to track deployment success rates, duration trends, and failure patterns across all services?
2. What metrics would you expose from a CI/CD pipeline to detect when deployment frequency is declining or failure rates are increasing?

## Automation & GitOps Questions

1. How do you implement a fully automated GitOps pipeline where a code commit triggers a build, test, image push, manifest update, and Argo CD sync without manual intervention?
2. How would you automate the creation of per-environment CI/CD pipelines for new microservices using Tekton and a self-service developer portal?

## Real-Time Production Issues

1. Your entire CI/CD pipeline infrastructure is down, and you need to make an emergency hotfix deployment to production. What is your manual deployment procedure, and how do you document the out-of-band change?
2. A CI/CD pipeline has deployed a broken configuration to 10 production services simultaneously due to a shared values file change. How do you execute a coordinated rollback across all affected services?
3. A container image with a critical security vulnerability has been deployed to production by the CI/CD pipeline before the vulnerability was detected. What is your incident response and remediation process?
