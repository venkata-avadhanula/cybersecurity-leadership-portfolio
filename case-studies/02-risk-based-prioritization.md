# Case Study: Risk-Based Vulnerability Prioritization

## Challenge

Large vulnerability queues can overwhelm remediation teams when work is sequenced primarily by CVSS severity. A severity-only approach may not adequately reflect active exploitation, internet exposure, asset criticality, or operational constraints.

## Approach described in my experience

- Used contextual signals including Qualys TruRisk, CVSS, CISA KEV, exploitability, asset criticality, and external exposure.
- Prioritized internet-facing and CISA KEV-listed findings ahead of higher-volume findings when risk justified doing so.
- Used executive SLA reporting and ageing data to make stalled remediation visible.
- For fragile OT devices, worked with relevant teams to consider mitigating controls where immediate patching could threaten production, and revisited decisions as change windows became available.

## Reported outcomes

My resume records:
- MTTR reduced from 26 days to 11 days.
- Average vulnerabilities per host reduced from 22.5 to 7.5 (approximately 67%).

These are career results stated in my resume; no client-specific data or underlying dashboards are included here.

## Reusable decision factors

| Factor | Example question |
|---|---|
| Exploitability | Is there credible evidence that the weakness can be exploited? |
| Known exploitation | Is it listed in CISA KEV? |
| Exposure | Is the asset internet-facing or otherwise reachable? |
| Criticality | What business service depends on the asset? |
| Compensating controls | Are effective mitigations in place while a fix is pending? |
| Change constraints | Can remediation be completed safely within the required window? |

## Leadership lesson

Prioritization should direct limited remediation capacity toward the exposures that matter most to the organization, while making exceptions explicit, time-bound, and reviewable.
