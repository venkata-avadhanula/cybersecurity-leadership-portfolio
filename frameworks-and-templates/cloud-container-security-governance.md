# Cloud & Container Security Governance Framework

A leadership-oriented framework for governing cloud, workload and container exposure. This document focuses on ownership, risk and operating controls rather than vendor-specific implementation instructions.

## 1. Scope

Include, as applicable:
- Cloud accounts, subscriptions, projects and regions.
- Compute instances, managed services and serverless workloads.
- Container registries, images, orchestration platforms and runtime workloads.
- Identities, roles, service accounts, secrets and machine credentials.
- Network paths, public endpoints, storage and data services.
- Infrastructure-as-code repositories and deployment pipelines.

## 2. Control domains

| Domain | Governance questions | Evidence |
|---|---|---|
| Inventory and ownership | Are accounts, workloads and services inventoried and owned? | Cloud inventory, tags, service register |
| Identity | Are privileged identities, workload identities and permissions governed? | IAM reviews, privilege reports |
| Configuration | Are secure baselines defined and drift monitored? | CSPM findings, policy results |
| Vulnerability management | Are images, hosts and workloads assessed with appropriate methods? | Image scan results, host findings, remediation records |
| Secrets | Are secrets centrally managed, rotated and prevented from entering source control? | Secret-scanning results, vault policy |
| Network exposure | Are public paths intentional and reviewed? | Exposure inventory, firewall/security-group rules |
| Data protection | Are sensitive data stores classified and protected? | Data classification, encryption and access evidence |
| Build and deployment | Are artifacts trusted and pipelines protected? | CI/CD controls, provenance and approval records |
| Runtime | Are workloads monitored and response paths defined? | Runtime telemetry, incident playbooks |
| Resilience | Are backup, recovery and regional dependencies tested? | Recovery tests and service continuity evidence |

## 3. Vulnerability lifecycle for cloud-native workloads

1. Discover assets and establish ownership at account, workload and service levels.
2. Scan container images before deployment and define remediation gates proportionate to risk.
3. Assess running workloads and host operating systems using suitable supported methods.
4. Correlate findings to image digest, deployed workload, cluster, namespace and business service.
5. Prioritize using exploitability, reachability, privilege, data sensitivity and service criticality.
6. Assign remediation to image, platform, application or cloud owners.
7. Rebuild from a corrected base image where appropriate; avoid relying only on patching a running container.
8. Validate the deployed artifact and remove superseded vulnerable images where policy requires.
9. Track exceptions, drift and recurrence.

## 4. Shared responsibility and ownership

Document responsibility across cloud provider, central cloud platform, security, application teams, data owners and managed service providers. The exact split depends on service model and contract; never assume the provider secures customer identities, configurations, data or application code.

## 5. Metrics

- Inventory coverage by account, subscription and environment.
- Percentage of workloads with accountable owners.
- Image scanning coverage before deployment.
- Critical workload exposure and remediation age.
- Misconfiguration recurrence and time to correct.
- Privileged identity review completion.
- Public exposure exceptions and expiry hygiene.
- Percentage of production workloads on approved base images.
- Policy-as-code compliance and drift remediation.

## 6. Governance cadence

- Weekly: critical workload exposures, public access, exploitable vulnerabilities and remediation blockers.
- Monthly: cloud service scorecards, ownership gaps, exceptions and drift.
- Quarterly: control design, cloud risk appetite, architecture changes and resilience.

## 7. Implementation checklist

- [ ] Define cloud account and workload inventory sources.
- [ ] Assign accountable owners and criticality.
- [ ] Establish baseline policies and exception workflow.
- [ ] Integrate image scanning into CI/CD.
- [ ] Define runtime and host assessment coverage.
- [ ] Correlate cloud assets with vulnerability and CMDB records.
- [ ] Establish remediation SLAs and validation evidence.
- [ ] Review privileged access and secrets controls.
- [ ] Publish service-level risk reporting.

## References

- [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
- [NIST SP 800-204D: Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines](https://csrc.nist.gov/pubs/sp/800/204/d/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
