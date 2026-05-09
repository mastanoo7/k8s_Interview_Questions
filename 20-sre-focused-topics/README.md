# SRE-Focused Kubernetes Topics Interview Questions

## Core Concepts

1. What is the difference between SLI, SLO, and SLA in the context of Kubernetes-hosted services, and how do you define each for a microservices application?
2. What is an error budget, and how do you calculate and track it for a Kubernetes service with a 99.9% availability SLO?
3. How do you implement SLO-based alerting in Kubernetes using Prometheus and tools like Sloth or pyrra?
4. What is the difference between availability, reliability, and durability in the context of Kubernetes workloads?
5. How do you implement capacity planning for a Kubernetes cluster, and what metrics do you use to forecast future resource needs?
6. What is the role of chaos engineering in SRE, and how do you implement controlled chaos experiments in a Kubernetes environment?
7. How does the concept of toil apply to Kubernetes operations, and what are examples of toil that can be eliminated through automation?
8. What is a runbook, and how do you design effective runbooks for common Kubernetes operational scenarios?
9. How do you implement auto-healing for Kubernetes workloads, and what are the limitations of Kubernetes' built-in self-healing mechanisms?
10. What is the difference between MTTR (Mean Time to Recovery) and MTBF (Mean Time Between Failures), and how do you track both for Kubernetes services?
11. How do you implement on-call rotation management for a Kubernetes platform team, and what escalation policies are appropriate?
12. What is the difference between proactive and reactive incident management, and how does SRE shift the balance toward proactive approaches?
13. How do you implement disaster recovery testing for Kubernetes clusters without impacting production availability?
14. What is the role of postmortems in SRE, and how do you conduct a blameless postmortem for a Kubernetes-related incident?
15. How do you measure and improve the deployment reliability of a Kubernetes platform using DORA metrics?

## Intermediate Concepts

1. How do you implement multi-window, multi-burn-rate alerting for SLOs in Prometheus to balance alert sensitivity and specificity?
2. What is the difference between a hard SLO and a soft SLO, and how do you handle SLO violations differently for each?
3. How do you implement chaos engineering using Chaos Mesh or LitmusChaos in a Kubernetes environment, and what experiments are most valuable?
4. What is the relationship between error budgets and deployment frequency, and how do you use error budget consumption to gate releases?
5. How do you implement automated incident detection and response for Kubernetes using tools like PagerDuty, OpsGenie, or VictorOps?
6. What is the difference between a degraded service and a complete outage in Kubernetes, and how do you define severity levels for each?
7. How do you implement capacity-based autoscaling that accounts for both current load and predicted future load?
8. What is the role of synthetic monitoring (probes) in Kubernetes SRE, and how do you implement it using Blackbox Exporter?
9. How do you implement a service dependency map for a Kubernetes environment to understand blast radius during incidents?
10. What is the difference between horizontal and vertical scaling strategies for Kubernetes workloads, and how do you choose between them?

## Advanced Concepts

1. How would you design an SRE practice for a Kubernetes platform serving 500 microservices with different reliability requirements?
2. What is the relationship between Kubernetes resource management (requests, limits, QoS) and service reliability, and how do you optimize for both?
3. How do you implement progressive delivery with automated SLO-based promotion and rollback using Argo Rollouts?
4. What is the role of game days in Kubernetes SRE, and how do you design and execute a game day exercise for a production cluster?
5. How do you implement a reliability engineering program that balances feature velocity with stability for a Kubernetes platform?

## Scenario-Based Questions

1. Your service's error budget is 80% consumed with 2 weeks remaining in the month. The development team wants to deploy a major feature. How do you make the deployment decision and communicate it?
2. A Kubernetes service is experiencing a 2% error rate, which is within SLO but trending upward. How do you investigate and address the trend before it breaches the SLO?
3. A chaos experiment accidentally caused a production outage instead of a controlled failure. How do you respond, and how do you improve the chaos engineering process?
4. Your team is spending 60% of their time on toil related to manual Kubernetes operations. How do you identify, prioritize, and eliminate the toil?
5. A postmortem reveals that a Kubernetes incident was caused by a configuration change that bypassed the normal review process. How do you implement controls to prevent this?

## Troubleshooting Questions

1. A Kubernetes service is meeting its availability SLO but failing its latency SLO. How do you diagnose whether the latency issue is in the application, the infrastructure, or the network?
2. Error budget alerts are firing, but you cannot identify a specific failing component. How do you use distributed tracing and metrics to find the root cause?
3. A Kubernetes cluster is experiencing intermittent node failures that are consuming error budget. How do you determine whether the failures are hardware, software, or configuration related?
4. After implementing chaos engineering, you discover that your Kubernetes service does not recover automatically from a specific failure mode. How do you improve the resilience?
5. A Kubernetes service's p99 latency is spiking periodically but the p50 is normal. What are the likely causes, and how do you investigate?

## Security Questions

1. How do you implement security SLOs for a Kubernetes platform, and what metrics would you use to measure security posture over time?
2. What is the relationship between security incidents and error budget consumption, and how do you account for security-related downtime in SLO calculations?
3. How do you implement automated security scanning as part of the SRE reliability pipeline to detect vulnerabilities before they cause incidents?

## Monitoring & Observability Questions

1. How do you design a Kubernetes observability strategy that provides the right level of detail for SRE incident response without overwhelming operators with data?
2. What is the difference between symptom-based alerting and cause-based alerting, and why do SREs prefer symptom-based alerts for Kubernetes services?

## Automation & GitOps Questions

1. How do you implement automated runbook execution for common Kubernetes incidents using tools like Argo Events or custom operators?
2. How would you build a self-healing Kubernetes platform that automatically detects and remediates common failure patterns without human intervention?

## Real-Time Production Issues

1. Your Kubernetes platform is experiencing a major incident affecting 30% of services. You are the incident commander. Walk through your incident management process from detection to resolution.
2. A Kubernetes service has been silently failing for 6 hours without triggering any alerts. How do you investigate the alerting gap and improve detection coverage?
3. After a successful chaos experiment, a real failure occurs using the same failure mode, but the service does not recover as expected. How do you manage this incident and update your resilience strategy?
