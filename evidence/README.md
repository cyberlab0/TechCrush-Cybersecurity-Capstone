# Validation and evidence

## Network security

| Test | Recorded outcome |
|---|---|
| VLAN connectivity | Same-VLAN communication succeeded; selected cross-VLAN paths blocked |
| Hyper-V connectivity | Bidirectional ping and SSH session established |
| TCP reconnaissance | TCP/22 open; 65,534 closed |
| OS fingerprinting | No exact match |
| ICMP analysis | Documented during lab |
| SSH and Nmap packet analysis | Methodology documented; original captures not currently available |
| Encryption and hashing | AES-256-CBC and SHA-256 exercise |

## Incident response and SIEM

| Exercise | Validation scope |
|---|---|
| Incident response playbooks | Proposed operational procedures |
| Endpoint monitoring | Two active agents recorded |
| Linux authentication | Rules 5503 and 5557 recorded |
| Windows audit-log clearing | Event 1102 and rule 63103 recorded |

## Artifact availability

Original screenshots, packet captures and raw logs are not currently published in this repository. Results are limited to the training exercises; no production security assurance is claimed. Remote SSH brute-force activity and exact Wazuh inventory details remain unconfirmed.
