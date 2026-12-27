# Project 3 — Wazuh SIEM deployment

Collaborative Group 20 deliverable.

## Architecture

Wazuh manager stack (4.x) deployed from an OVA in Oracle VirtualBox; Windows 10 and Kali Linux agents connected to the manager. Dashboard evidence in the report shows two active endpoints.

```mermaid
flowchart LR
 L[Kali Linux agent] --> M[Wazuh manager]
 W[Windows 10 agent] --> M
 M --> D[Dashboard and threat hunting]
 D --> A[Alert analysis and MITRE ATT&CK]
```

Deployment involved importing the appliance, registering agents, starting agent services and confirming active status in the dashboard. Exact hostnames and versions are not asserted because the source records are inconsistent. Credentials and environment-specific identifiers are omitted.

## Detection exercises

| Activity | Reported detection | ATT&CK association | Interpretation |
|---|---|---|---|
| Local Linux authentication failures | 5503, 5557 | T1110.001 | Password guessing scenario; remote SSH/Hydra not established |
| Linux sudo elevation | 5402 | T1548.003 | Administrative elevation; not necessarily malicious |
| Sensitive account-file access exercise | Mapping reported | T1003.008 | Credential-access scenario; raw event not available |
| Windows Security log clearing | 63103 / Event ID 1102 | T1070.001 | Audit-log clearing observed in report |

The report includes a dashboard count of 304 failed-login events; the count is not independently attributable to a single simulation without raw logs and a verified time window. Rule levels are not equivalent to incident severity.

## SOC workflow

Review alert metadata, correlate endpoint identity and timestamps, inspect surrounding authentication or administrative events, assess authorization and impact, preserve evidence and escalate according to organizational policy.

See [incident investigation](incident-report.md) for the Windows case.

Source: Group 20 report, pp. 19–30; presentation script, slides 12–15.
