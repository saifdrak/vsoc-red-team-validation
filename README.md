# Vehicle SOC (vSOC): Red-Team Validation

**Cloud-Connected Automotive Endpoint Defense: Building and Red-Team Validating a Vehicle Security Operations Center (vSOC)**

Bachelor graduation project, School of Computing, German Jordanian University (GJU), August 2026.
Supervisor: Dr. Ismail Hababeh.

> **Disclaimer:** All work was done in an isolated laboratory environment (two virtual machines on a private network). Nothing here targets real vehicles, production systems or third parties. The material is for educational purposes only.

## Overview

Modern vehicles expose web APIs, diagnostic interfaces and telemetry brokers, which form a new, safety-critical attack surface. This two-person project builds and validates a **cloud-native Vehicle SOC** for a simulated connected-vehicle backend:

- **Defensive track:** a vSOC based on Microsoft Sentinel (SIEM/SOAR) that detects attacks on four layers (application, network, telemetry, behaviour), maps every detection to **MITRE ATT&CK**, alerts an analyst by email and automatically blocks the attacker at the vehicle's firewall.
- **Offensive track:** a structured **red-team penetration test** from Kali Linux against the same target, used to prove that each attack is detected and contained.

This repository documents the **offensive track** (my part of the project).

## Lab architecture

```
 Kali Linux VM (attacker)  ──attacks──▶  carserver VM (simulated vehicle backend)
                                          Ubuntu Server 24.04
                                          Apache · Mosquitto (MQTT) · ufw
                                                  │ logs (Azure Monitor Agent / Azure Arc)
                                                  ▼
                                   Microsoft Azure: Log Analytics + Sentinel
                                   Logic App playbooks → BlockedIPs watchlist
                                                  │
                                   carserver reads watchlist → ufw deny
```

## My role: red team

I designed and executed the attack sequence below and verified that the defence reacts correctly to each step.

| # | Attack | Tools | Target |
|---|--------|-------|--------|
| 1 | Reconnaissance (interface and service discovery) | `ip`, `nmap` | Network / web service |
| 2 | MQTT telemetry injection (spoofed speed, tyre pressure, engine temperature) | `mosquitto_pub` | MQTT broker |
| 3 | HTTP command injection / RCE probe | `curl` | Apache web app |
| 4 | Administrative-interface enumeration | `curl` | `/admin/`, `/admin/config`, `/admin/users` |
| 5 | Path traversal and sensitive-data access | `curl` | Web app |
| 6 | Credential brute-force against the admin login | `hydra` | Admin login |
| 7 | Denial of service (request flood) | Bash loop with `curl` | Web service |

## Results

Every attack was executed live and checked end-to-end (log ingestion, detection rule, incident, email, firewall response).

| Attack | Detection layer | MITRE ATT&CK | Automated response |
|--------|-----------------|--------------|--------------------|
| Nmap port scan | Network (firewall log) | T1046 | Incident, email, block during reconnaissance |
| HTTP command injection | Application (web log) | T1059 / T1190 | Incident, email, auto-block |
| Admin enumeration / privilege access | Application (web log) | T1068 | Incident, email, auto-block |
| Path traversal | Application (web log) | T1068 | Incident, email, auto-block |
| Credential brute-force (Hydra) | Application (web log) | T1110 | Incident, email, auto-block |
| MQTT telemetry injection | Telemetry (MQTT log) | T1565 | High-severity alert (email) |
| Denial-of-service flood | Behaviour (anomaly rule, Isolation Forest) | T1499 | Incident (flagged as abnormal) |

Key finding: the port scan is detected and the attacker is **blocked at the firewall during reconnaissance**, before the web application is ever reached. The attacker is contained about a minute after detection. Total time from attack to block is several minutes because of cloud log-ingestion delay.

Design note: MQTT alerts are deliberately **not** auto-blocked, since a telemetry message carries no attacker IP and may be a genuine safety signal.

## Technologies

Kali Linux · Nmap · Hydra · curl · Mosquitto · Ubuntu Server · Apache · ufw · Microsoft Sentinel · Azure Log Analytics · Azure Arc · Logic Apps · KQL · MITRE ATT&CK · Python (scikit-learn) · Bash

## Repository structure

```
├── README.md
├── attacks/            # attack playbook: commands and expected results
├── results/            # validation results
├── screenshots/        # evidence from the red-team test
└── docs/               # full project report (PDF)
```

## Team

- **Saif Drak**: offensive track (red-team penetration test)
- **Mohammad Ifsaisi**: defensive track (vSOC design and implementation)

## Standards and references

Aligned with the goals of UNECE Regulation No. 155 and ISO/SAE 21434. See the project report in `docs/` for the full reference list.
