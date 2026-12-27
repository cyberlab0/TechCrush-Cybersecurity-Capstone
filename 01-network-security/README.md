# Project 1 — Networking and securing data transmission

Implementation responsibility: Michael Olowoselu.

## Architecture

Cisco Packet Tracer: one router, two switches and eight workstations. Router-on-a-stick provides departmental gateways; extended ACLs restrict interdepartmental traffic.

```mermaid
flowchart TD
 R[R1 router] --- S1[SW1]
 S1 --- S2[SW2]
 S1 --- A[Administration VLAN 10]
 S1 --- B[Finance VLAN 20]
 S2 --- C[IT VLAN 30]
 S2 --- D[HR VLAN 40]
```

Logical topology; physical port details below.

| VLAN | Department | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 | .11, .12 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 | .11, .12 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | .11, .12 |
| 40 | HR | 192.168.40.0/24 | 192.168.40.1 | .11, .12 |

SW1 Fa0/2–3: VLAN 10; Fa0/4–5: VLAN 20. SW2 Fa0/2–3: VLAN 30; Fa0/4–5: VLAN 40. Reported trunk ports SW1 Gi0/2 and SW2 Gi0/1 allow VLANs 10,20,30,40. R1 Gi0/0 subinterfaces .10, .20, .30 and .40 were reported up/up. ACLs BLOCK_VLAN10 through BLOCK_VLAN40 deny traffic to other departmental subnets and permit other traffic.

Validation commands: `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show access-lists`.

| Test | Recorded result |
|---|---|
| PC-A1 to PC-A2 | 4/4 replies |
| PC-A1 to PC-B1 | Destination host unreachable |
| PC-A1 to PC-C1 | Destination host unreachable |
| PC-A1 to gateway | 4/4 replies |

These tests support the intended policy for tested paths; they do not establish exhaustive isolation.

## Hyper-V lab

| System | Role | Private address | Interface |
|---|---|---|---|
| Ubuntu Server | Target | 10.10.10.10/24 | eth1 |
| Kali Linux | Security workstation | 10.10.10.20/24 | eth0 |

Ubuntu 24.04.4 LTS is recorded in the VM section; an inconsistent installer listing is excluded. Bidirectional ping returned zero loss in the report. OpenSSH was enabled on Ubuntu and remote login from Kali demonstrated with hostname and identity checks.

## Nmap reconnaissance

Nmap 7.99, authorized private target only.

```bash
sudo nmap -sn --reason 10.10.10.10
sudo nmap -sS -p- -T3 --reason 10.10.10.10
sudo nmap -sV -p 22 --reason 10.10.10.10
sudo nmap -O --osscan-guess --reason 10.10.10.10
```

Host discovery succeeded. TCP/22 was open (OpenSSH 9.6p1 Ubuntu); 65,534 ports were closed. OS fingerprinting returned no exact match. A DNS configuration warning did not prevent IP-based discovery. An open port alone is not proof of a vulnerability.

## Packet analysis

| Traffic | Wireshark display filter | Interpretation |
|---|---|---|
| ICMP | `icmp && ip.addr == 10.10.10.10` | Echo requests and replies support connectivity analysis |
| SSH | `ip.addr == 10.10.10.10 && tcp.port == 22` | TCP handshake, SSH negotiation and encrypted session traffic |
| Nmap | `ip.addr == 10.10.10.10 && tcp` | SYN, SYN-ACK and RST patterns can distinguish scan responses |

ICMP screenshot is included in the original report. SSH and Nmap capture methodology is documented, but corrected original captures are unavailable for independent validation. The interpretations above describe expected protocol behaviour, not newly verified packet observations.

## Data protection

The exercise used AES-256-CBC encryption and SHA-256 digests. Encryption protects confidentiality; hashing supports integrity comparison against a trusted reference. Different plaintext and ciphertext digests are expected and do not alone establish transfer integrity. For production, prefer authenticated encryption and verify matching digests of the same artifact before and after transfer.

## Recommendations

Restrict SSH to authorized users, prefer key-based authentication, patch services, review ACLs, monitor traffic and repeat tests after configuration changes.

Source: Group 20 technical report, pp. 1–14; presentation script, slides 2–6.
