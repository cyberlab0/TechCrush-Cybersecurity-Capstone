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

![Cisco Packet Tracer departmental network topology.](../topology.png)

*Cisco Packet Tracer departmental network topology.*


| VLAN | Department | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 | .11, .12 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 | .11, .12 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | .11, .12 |
| 40 | HR | 192.168.40.0/24 | 192.168.40.1 | .11, .12 |

SW1 Fa0/2–3: VLAN 10; Fa0/4–5: VLAN 20. SW2 Fa0/2–3: VLAN 30; Fa0/4–5: VLAN 40. Reported trunk ports SW1 Gi0/2 and SW2 Gi0/1 allow VLANs 10,20,30,40. R1 Gi0/0 subinterfaces .10, .20, .30 and .40 were reported up/up. ACLs BLOCK_VLAN10 through BLOCK_VLAN40 deny traffic to other departmental subnets and permit other traffic.

Validation commands: `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show access-lists`.

![SW1 trunk configuration.](../sw1-trunk.png)

*SW1 trunk configuration.*


![SW2 departmental VLAN assignments.](../sw2-vlans.png)

*SW2 departmental VLAN assignments.*


![SW2 trunk configuration.](../sw2-trunk.png)

*SW2 trunk configuration.*


![Router interface and subinterface status.](../router-interfaces.png)

*Router interface and subinterface status.*


![Departmental access control lists.](../router-acls.png)

*Departmental access control lists.*


| Test | Recorded result |
|---|---|
| PC-A1 to PC-A2 | 4/4 replies |
| PC-A1 to PC-B1 | Destination host unreachable |
| PC-A1 to PC-C1 | Destination host unreachable |
| PC-A1 to gateway | 4/4 replies |

These tests support the intended policy for tested paths; they do not establish exhaustive isolation.

![Same-VLAN connectivity test.](../same-vlan.png)

*Same-VLAN connectivity test.*


![Cross-VLAN connectivity restriction test.](../cross-vlan.png)

*Cross-VLAN connectivity restriction test.*


![Default gateway connectivity test.](../gateway.png)

*Default gateway connectivity test.*


## Hyper-V lab

| System | Role | Private address | Interface |
|---|---|---|---|
| Ubuntu Server | Target | 10.10.10.10/24 | eth1 |
| Kali Linux | Security workstation | 10.10.10.20/24 | eth0 |

The Ubuntu target was documented as Ubuntu 24.04.4 LTS. Bidirectional ping returned zero loss. OpenSSH was enabled on Ubuntu and remote login from Kali demonstrated with hostname and identity checks.



![Kali private network interface.](../kali-ip.png)

*Kali private network interface.*


![Kali-to-Ubuntu connectivity test.](../kali-ping.png)

*Kali-to-Ubuntu connectivity test.*


![Ubuntu-to-Kali connectivity test.](../ubuntu-ping.png)

*Ubuntu-to-Kali connectivity test.*

## Nmap reconnaissance

Nmap 7.99, authorized private target only.

```bash
sudo nmap -sn --reason 10.10.10.10
sudo nmap -sS -p- -T3 --reason 10.10.10.10
sudo nmap -sV -p 22 --reason 10.10.10.10
sudo nmap -O --osscan-guess --reason 10.10.10.10
```

Host discovery succeeded. TCP/22 was open (OpenSSH 9.6p1 Ubuntu); 65,534 ports were closed. OS fingerprinting returned no exact match. A DNS configuration warning did not prevent IP-based discovery. An open port alone is not proof of a vulnerability.



![Full TCP port scan results.](../tcp-scan.png)

*Full TCP port scan results.*


![SSH service version detection.](../service-detection.png)

*SSH service version detection.*


![OS fingerprinting results.](../os-detection.png)

*OS fingerprinting results.*

## Packet analysis

| Traffic | Wireshark display filter | Interpretation |
|---|---|---|
| ICMP | `icmp && ip.addr == 10.10.10.10` | Echo requests and replies support connectivity analysis |
| SSH | `ip.addr == 10.10.10.10 && tcp.port == 22` | TCP handshake, SSH negotiation and encrypted session traffic |
| Nmap | `ip.addr == 10.10.10.10 && tcp` | SYN, SYN-ACK and RST patterns can distinguish scan responses |

ICMP analysis was documented during the lab. SSH and Nmap capture methodology is documented, but corrected original captures are unavailable for independent validation. The interpretations above describe expected protocol behaviour, not newly verified packet observations.



![Wireshark capture interface.](../capture-interface.png)

*Wireshark capture interface.*


![SSH capture file listing; not a packet-level analysis.](../ssh-capture-files.png)

*SSH capture file listing; not a packet-level analysis.*

## Data protection

The exercise used AES-256-CBC encryption and SHA-256 digests. Encryption protects confidentiality; hashing supports integrity comparison against a trusted reference. Different plaintext and ciphertext digests are expected and do not alone establish transfer integrity. For production, prefer authenticated encryption and verify matching digests of the same artifact before and after transfer.



![Encryption and SHA-256 hashing exercise.](../hashing.png)

*Encryption and SHA-256 hashing exercise.*

## Recommendations

Restrict SSH to authorized users, prefer key-based authentication, patch services, review ACLs, monitor traffic and repeat tests after configuration changes.

