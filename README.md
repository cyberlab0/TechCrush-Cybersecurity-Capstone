# Cybersecurity Capstone | Network Security, Incident Response & SIEM

**TechCrush · Cohort 7 · Group 20 · 2026**

**Michael Olowoselu — Project 1 implementation and group presenter**

This portfolio documents a collaborative training capstone covering network segmentation, secure remote administration, incident response planning and endpoint security monitoring. My individual responsibility was Project 1; I also presented the group's work. Projects 2 and 3 are credited to Group 20.

## Project highlights

| Area | Outcome |
|---|---|
| Network segmentation | Four departmental VLANs; tested same-VLAN connectivity and blocked selected cross-VLAN paths |
| Virtual lab | Ubuntu and Kali connected over a private Hyper-V network; bidirectional ping and SSH documented |
| Reconnaissance | 65,535 TCP ports scanned; TCP/22 open, 65,534 closed |
| Incident response | Three playbooks for phishing, ransomware and DDoS |
| SIEM | Two endpoint agents reported active; Linux authentication and Windows audit-log events documented |
| Detection investigation | Windows Event ID 1102, Wazuh rule 63103, MITRE ATT&CK T1070.001 |

## Technical documentation

- [Network security and lab implementation](01-network-security/README.md)
- [Incident response playbooks](02-incident-response/README.md)
- [Wazuh deployment and detection analysis](03-wazuh-siem/README.md)
- [Windows audit-log clearing investigation](03-wazuh-siem/incident-report.md)
- [Evidence and limitations](evidence/README.md)
- [Contributions and presentation](CONTRIBUTIONS.md)

## Skills demonstrated

Network design, IPv4 subnetting, VLANs, 802.1Q trunks, ACLs, Linux administration, SSH, Nmap, packet-analysis methodology, encryption and hashing. The team project additionally covers incident triage, endpoint telemetry, SIEM alert interpretation and MITRE ATT&CK mapping.

## Scope

All testing described here concerns training environments. Results are limited to the documented tests, not a production security certification. Original reports are retained privately; this public edition excludes credentials and student identifiers. Missing raw captures and inconsistent source claims are explicitly identified in the evidence register.
