# Kubernetes Security & Compliance Interview Questions

## Core Concepts

1. What are the CIS Kubernetes Benchmarks, and how do you use them to assess and harden a Kubernetes cluster?
2. What is Falco, and how does it use eBPF or kernel modules to detect runtime security threats in Kubernetes?
3. How does Trivy perform container image vulnerability scanning, and what types of vulnerabilities does it detect?
4. What is the difference between static analysis (image scanning) and runtime security monitoring in a Kubernetes security posture?
5. How do you implement secrets encryption at rest in Kubernetes, and what encryption providers are available?
6. What is the SLSA (Supply-chain Levels for Software Artifacts) framework, and how does it apply to Kubernetes workload security?
7. How does Kubernetes audit logging work, and what audit policy levels (`None`, `Metadata`, `Request`, `RequestResponse`) capture different amounts of data?
8. What is the difference between image scanning tools like Trivy, Grype, and Snyk in terms of vulnerability database coverage and CI integration?
9. How do you implement compliance auditing for Kubernetes clusters against standards like SOC 2, PCI-DSS, or HIPAA?
10. What is the role of a Software Bill of Materials (SBOM) in Kubernetes security, and how do you generate and consume SBOMs?
11. How does `kube-bench` work, and what does it check against the CIS Kubernetes Benchmark?
12. What is the difference between preventive controls (admission policies) and detective controls (runtime monitoring) in Kubernetes security?
13. How do you implement network traffic auditing in Kubernetes to detect anomalous communication patterns?
14. What is the Kubernetes Security Benchmark for managed services (EKS, AKS, GKE), and how does it differ from self-managed cluster benchmarks?
15. How do you implement a vulnerability management program for container images in a large-scale Kubernetes environment?

## Intermediate Concepts

1. How do you configure Falco rules to detect specific attack patterns like privilege escalation, reverse shells, and cryptocurrency mining?
2. What is the difference between Falco's kernel module and eBPF driver, and when would you choose one over the other?
3. How do you implement image admission control using Cosign and Kyverno to enforce image signing policies?
4. What is the `kube-hunter` tool, and how do you use it to identify attack vectors in a Kubernetes cluster?
5. How do you implement runtime security policies using Seccomp profiles to restrict system calls for production containers?
6. What is the difference between a Kubernetes audit log and a Falco alert in terms of what they capture and when they fire?
7. How do you implement continuous compliance monitoring for Kubernetes using tools like Starboard or Trivy Operator?
8. What is the role of the Kubernetes `PodSecurityAdmission` controller in enforcing Pod Security Standards?
9. How do you implement a software supply chain security pipeline that covers code, build, image, and deployment stages?
10. What is the difference between vulnerability severity levels (Critical, High, Medium, Low) and how do you prioritize remediation?

## Advanced Concepts

1. How would you design a comprehensive Kubernetes security architecture that covers identity, network, workload, and data security layers?
2. What is the eBPF-based security model, and how do tools like Tetragon provide deeper security visibility than traditional approaches?
3. How do you implement a zero-trust security model for Kubernetes that assumes breach and verifies every request?
4. What are the security implications of Kubernetes API server aggregation, and how do you secure aggregated API endpoints?
5. How do you implement automated security remediation in Kubernetes, where policy violations trigger automated corrective actions?

## Scenario-Based Questions

1. A security scan reveals that 30% of your production container images have critical CVEs. You need to remediate within 72 hours. How do you prioritize and execute the remediation?
2. Falco has detected a container attempting to write to `/etc/passwd`. How do you respond to this potential container escape attempt?
3. A compliance audit requires you to demonstrate that all Kubernetes API access is logged and that no privileged containers are running. How do you provide this evidence?
4. You need to implement PCI-DSS compliance for a Kubernetes cluster that processes payment data. What are the key controls you need to implement?
5. A penetration test has identified that an attacker with pod exec access can escalate to cluster-admin. How do you remediate this privilege escalation path?

## Troubleshooting Questions

1. Falco is generating thousands of alerts per minute, making it impossible to identify real threats. How do you tune Falco rules to reduce noise without missing genuine threats?
2. An image admission webhook is blocking deployments but not providing clear error messages about why images are being rejected. How do you debug the policy?
3. After enabling Kubernetes audit logging, the API server is experiencing increased latency. How do you tune the audit policy to reduce overhead?
4. A compliance scan shows that several nodes are failing CIS benchmark checks after a cluster upgrade. How do you identify which checks are failing and remediate them?
5. Trivy is reporting false positives for vulnerabilities that have been patched in the OS but not in the vulnerability database. How do you handle false positives in your vulnerability management process?

## Security Questions

1. How do you implement a defense-in-depth strategy for Kubernetes that provides multiple layers of security controls?
2. What are the most critical Kubernetes security misconfigurations that attackers commonly exploit, and how do you detect them?
3. How do you implement security incident response for a Kubernetes cluster, including evidence collection and forensic analysis?

## Monitoring & Observability Questions

1. How do you build a security operations center (SOC) dashboard for Kubernetes that provides real-time visibility into security events?
2. What Falco rules and Kubernetes audit events would you correlate to detect a credential theft and lateral movement attack?

## Automation & GitOps Questions

1. How do you implement security policy as code using Kyverno or OPA/Gatekeeper with automated testing in a CI pipeline?
2. How would you automate the generation and distribution of compliance reports for multiple Kubernetes clusters on a scheduled basis?

## Real-Time Production Issues

1. You receive a security alert that a container in production is communicating with a known command-and-control server. What is your immediate containment and investigation process?
2. A zero-day vulnerability has been disclosed in the container runtime used by your cluster. How do you assess the exposure and implement emergency mitigations?
3. An internal audit reveals that service accounts with cluster-admin privileges have been used to access production secrets outside of normal business hours. How do you investigate and respond?
