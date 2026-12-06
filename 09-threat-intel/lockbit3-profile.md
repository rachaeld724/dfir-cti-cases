\# Threat Actor Profile: LockBit 3.0 (aka LockBit Black, BlackBit)



\*\*Product type:\*\* Threat actor profile (TA-001)

\*\*Model:\*\* Diamond Model

\*\*Motivation assessed:\*\* Financial — ransomware-as-a-service (RaaS)

\*\*Confidence:\*\* High (profile based on extensive public reporting and observed victim claiming patterns)



\## Executive Summary



LockBit 3.0 is the successor to LockBit 2.0 and remains among the most prolific RaaS offerings observed. The affiliate model means infection tradecraft varies by affiliate; however, the encryption payload, leak-site negotiation practice, and extortion tooling are centrally maintained. Initial access is predominantly brokered: purchased credentials, exploited perimeter VPN/appliance vulnerabilities, and phishing with attached loaders. Double extortion is standard — encryption paired with data-theft leakage threats on the Tor leak site, with a distributed-denial-of-service escalation option against non-communicative victims.



\## Diamond Model



| Vertex | Assessment |

|---|---|

| Adversary | LockBit 3.0 affiliates (core developers distinct from operators) |

| Capability | LockBit 3.0/Black locker (Windows/Linux/ESXi variants), StealBit exfiltration tool |

| Infrastructure | Affiliate-controlled C2 and exfil hosts; Tor negotiation panels; centralized leak site |

| Victim | Mid-size and enterprise, healthcare/manufacturing/professional services overrepresented; English-speaking regions prioritized (operationally—"no CIS/EU/LATAM former Soviet-aligned countries" claimed policy, low confidence) |



\## Key ATT\&CK Techniques



| Tactic | Technique | ID | Observed Detail |

|---|---|---|---|

| Initial Access | Exploit Public-Facing Application | T1190 | Perimeter VPN/appliance CVE exploitation by access brokers |

| Initial Access | Phishing | T1566 | Attached loaders leading to execution |

| Initial Access | Valid Accounts | T1078 | Purchased/brokered credentials, frequently without MFA |

| Execution | Command and Scripting Interpreter | T1059 | PowerShell stagers, batch droppers |

| Persistence | Boot or Logon Autostart Execution | T1547 | Scheduled tasks and run keys for locker persistence |

| Privilege Escalation | Abuse Elevation Control Mechanism | T1548 | UAC bypass routines bundled in locker |

| Defense Evasion | Impair Defenses | T1562 | Attempts to stop AV services; safe-mode reboot variants reported |

| Discovery | Network Share Discovery / Remote System Discovery | T1135 / T1018 | Pre-encryption enumeration, AD-driven |

| Lateral Movement | Remote Services: SMB/Admin Shares | T1021 | Hand-copied deployment of locker across shares |

| Collection | Archive Collected Data | T1560 | Pre-exfil archive, often password-protected |

| Exfiltration | Exfiltration Over C2 Channel | T1041 | StealBit or native tooling to attacker storage |

| Impact | Data Encrypted for Impact / Inhibit System Recovery | T1486 / T1490 | Volume shadow copy deletion, backup targeting, then encryption |

| Impact | Extortion | T1657 | Leak-site countdown, DDoS escalation, victim shaming |



\## Indicators Note



Locker binary hashes rotate with each build; host-based IOCs age quickly. Priority detection anchors are behavioural (shadow-copy deletion bursts, mass file-extension modification, safe-mode attempts) rather than static hashes. Feed-sourced IOCs from the LockBit leak-site correlation (victim industries/timing) support trend analysis but not blocking.



\## Detection Priorities (mapped to our telemetry)



1\. T1490 — wmic/vssadmin shadow-copy deletion sequences (event-traceable)

2\. T1486 — high-rate file rename/modification bursts on file servers

3\. T1021 — anomalous admin-share writes followed by remote execution

4\. T1078 — sign-ins from residential/anomalous ASN ranges on VPN accounts lacking MFA



\## Analyst Judgment



Affiliate variance is the principal analytic trap: TTP reporting attributed to "LockBit" may reflect one affiliate's habits rather than the ransomware family's baseline. Assessments here are calibrated to techniques observed across multiple affiliate deployments; single-source affiliate behaviours are marked accordingly.



\*\*Sources:\*\* aggregated public vendor reporting and leak-site observation, 2024–2026. Specific vendor citations retained in working papers.

