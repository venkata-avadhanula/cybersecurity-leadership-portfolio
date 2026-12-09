# Continuous Threat Exposure Management (CTEM) Program Framework

> A practical, vendor-neutral program blueprint organized around the five CTEM stages. This is an implementation aid, not a certification or a substitute for a threat-led risk assessment.

## Program objective

Continuously identify, prioritize, validate and mobilize action against exposures that create meaningful business risk. Connect vulnerability management with attack surface management, cloud posture, identity, application security, configuration weaknesses and business context.

## The five stages

### 1. Scoping

**Purpose:** Decide which business services, assets, identities, environments and attack paths matter most.

Activities:
- Select business services based on criticality, data sensitivity, regulatory obligations and threat exposure.
- Map service owners, dependencies, trust boundaries and external entry points.
- Define scope, exclusions, assessment windows and safety constraints.
- Record assumptions and obtain service-owner agreement.

Outputs: scoped service register, ownership map, dependency map, assessment plan.

### 2. Discovery

**Purpose:** Build a current view of exposures across the defined scope.

Sources may include:
- External attack surface and DNS/certificate inventories.
- Endpoint and server vulnerability assessments.
- Cloud security posture and workload findings.
- Container and image scanning.
- Identity and privilege configuration.
- Application and API testing.
- Configuration, patch and asset-management systems.

Controls:
- Track source freshness, coverage, identity matching and duplicate handling.
- Distinguish confirmed findings from inferred or unvalidated observations.
- Record assessment method and limitations.

Outputs: normalized exposure inventory, coverage dashboard, data-quality exceptions.

### 3. Prioritization

**Purpose:** Rank exposures by likely business impact and practical exploitability.

Consider:
- Active exploitation and threat intelligence.
- Exploit likelihood and technical severity.
- Reachability, exposure and attack-path context.
- Asset/service criticality and business impact.
- Existing safeguards and compensating controls.
- Remediation complexity and dependencies.

Outputs: prioritized exposure backlog, rationale, owner, due date and escalation tier.

### 4. Validation

**Purpose:** Test whether prioritized exposures are real, reachable and consequential, using safe and authorized methods.

Examples:
- Confirm asset identity and finding applicability.
- Validate external reachability and attack paths.
- Review control effectiveness and segmentation.
- Use approved non-destructive testing or tabletop/simulation methods.
- Confirm remediation through reassessment.

Safety requirements:
- Obtain written authorization and rules of engagement.
- Protect production availability and sensitive data.
- Use qualified testers for specialized OT/ICS environments.
- Record test scope, method, result and limitations.

Outputs: validated exposure record, evidence, false-positive disposition, remediation or mitigation recommendation.

### 5. Mobilization

**Purpose:** Convert validated priorities into coordinated risk-reduction action.

Activities:
- Assign accountable service and technology owners.
- Create work items with evidence, priority, target date and validation criteria.
- Coordinate patching, configuration changes, identity controls, segmentation or compensating measures.
- Escalate blockers and time-bound risk exceptions.
- Verify closure and feed outcomes into prioritization.

Outputs: funded remediation plan, accountable work queue, approved exceptions, verified risk reduction.

## Governance model

| Forum | Cadence | Decisions |
|---|---|---|
| Exposure operations | Weekly | Priorities, data quality, ownership and blockers |
| Service risk review | Monthly | Service-level exposure, remediation plans and exceptions |
| Executive risk committee | Quarterly or on material change | Risk acceptance, investment and systemic risk decisions |

## Program scorecard

Track measures with explicit definitions and denominators:

- Scope coverage by business service.
- Asset and identity inventory confidence.
- Exposure discovery freshness.
- Percentage of priority exposures validated.
- Time from discovery to accountable ownership.
- Time to remediate validated priority exposures.
- Overdue and expiring exceptions.
- Recurrence rate and verified closure rate.
- Reduction in material attack paths or reachable exposures.

Avoid using raw finding counts as the sole measure of program success.

## 90-day adoption roadmap

**Days 0–30 — Establish**
- Select one or two critical business services.
- Define scope, owners, risk criteria and data sources.
- Baseline discovery and coverage quality.

**Days 31–60 — Operationalize**
- Normalize exposures and establish priority queues.
- Validate a sample of top risks safely.
- Integrate ticketing, escalation and exception workflows.

**Days 61–90 — Demonstrate**
- Measure ownership, validation and remediation cycle times.
- Review recurring causes and coverage gaps.
- Present an executive readout and scale-up recommendation.

## RACI starting point

| Activity | Security | Service owner | Technology owner | GRC |
|---|---|---|---|---|
| Scope and criticality | C | A | C | C |
| Discovery and normalization | A/R | C | C | I |
| Prioritization | A/R | C | C | C |
| Validation authorization | R | A | C | I |
| Remediation | C | A | R | I |
| Risk acceptance | C | A/R* | C | C |
| Reporting and assurance | A/R | C | C | R |

*A = accountable, R = responsible, C = consulted, I = informed. Risk acceptance authority must follow the organization's delegation of authority.*

## References

- [Gartner: Continuous Threat Exposure Management (CTEM)](https://www.gartner.com/en/articles/continuous-threat-exposure-management-ctem)
- [CISA KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [FIRST EPSS](https://www.first.org/epss/)
