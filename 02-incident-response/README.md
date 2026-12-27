# Project 2 — Incident response playbooks

Collaborative Group 20 deliverable for a hypothetical organizational environment. These are proposed procedures, not claims of live incident handling.

## Response model

Preparation → detection and analysis → containment → eradication → recovery → post-incident review. The report uses the traditional incident-response lifecycle; it is not presented as a certification of compliance with current NIST guidance.

| Phase | Phishing | Ransomware | DDoS |
|---|---|---|---|
| Prepare | MFA, email filtering, staff training | Offline backups, patching, endpoint protection | Provider contacts, traffic monitoring |
| Detect | Inspect sender, links, attachments and user actions | Identify affected hosts, files and alerts | Compare traffic and service health against baseline |
| Contain | Restrict accounts, revoke sessions, remove malicious messages | Isolate affected hosts, restrict shares, protect backups | Engage provider, filter traffic, rate-limit carefully |
| Eradicate | Remove malware and unauthorized account changes | Remove initial access path; rebuild where required | Maintain mitigation and address exposed infrastructure |
| Recover | Restore access after checks; monitor accounts | Restore verified backups gradually | Restore service gradually and monitor stability |
| Review | Improve email controls and awareness | Review entry path and backup effectiveness | Review disruption and mitigation effectiveness |

## Operational responsibilities

Incident commander coordinates decisions; technical lead investigates and contains; communications lead manages stakeholder updates; service owner validates restoration.

Proposed metrics: time to declare, time to contain, affected asset count and time to restore critical services. No measured response times are claimed.

## Investigation principles

Preserve relevant evidence before destructive remediation where practical. Confirm suspicious activity before declaring an incident; outages and traffic spikes may have benign causes. Record decisions, owners and timestamps. Validate recovery before closing an incident.

Source: Group 20 report, pp. 14–19; presentation script, slides 7–11.
